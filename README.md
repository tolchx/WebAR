# WebAR Interactive 3D Viewer

A complete, self-contained WebAR application using AR.js and A-Frame that runs entirely in the browser on mobile devices (iOS and Android) without requiring any native app installation.

## Features

### 🎯 Marker-based AR
- Uses the standard **Hiro marker** for initial tracking
- Displays interactive 3D scenes when marker is detected
- Support for multiple marker types (Hiro, Kanji, custom patterns)

### 🎮 Interactive UI Control Panel
- Semi-transparent overlay panel with mobile-optimized design
- Toggleable menu that doesn't obstruct camera view
- Touch-friendly controls for mobile devices

### 📦 3D Model Support
- **Upload GLTF/GLB or OBJ models** from device (client-side only)
- **Transform controls**: Scale, position (X/Y/Z), and rotation via sliders
- **Default fallback**: Animated red cube with bouncing effect

### 🎬 Animations
- **Continuous rotation** toggle
- **Pulse scaling** animation
- **Stop all animations** control
- Smooth transitions and mobile-optimized performance

### 🔊 Audio Integration
- **Upload custom audio** (MP3, WAV, OGG) from device
- **Play/pause ambient sound** with volume control
- **Default audio** fallback option
- Proper cleanup of audio resources

### 📱 Mobile Optimization
- **Responsive design** for touchscreens
- **Performance optimizations** for mobile devices
- **Efficient event listeners** and resource management
- **Auto-hide controls** when AR is active

## Quick Start

### Option 1: Local Testing with Static Server

1. **Download the files** to your local machine
2. **Install a static server** (if you don't have one):
   ```bash
   npm install -g serve
   ```
3. **Navigate to the project directory**:
   ```bash
   cd path/to/WebAR
   ```
4. **Start the server**:
   ```bash
   npx serve -s
   ```
   or
   ```bash
   serve -s
   ```
5. **The server will start** (usually on port 3000 or 5000)

### Option 2: Using Python's Built-in Server

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

### Option 3: Using Node.js http-server

```bash
npm install -g http-server
http-server -p 8000
```

## 🔒 HTTPS Setup for Mobile Testing

WebAR requires HTTPS to access the camera. Here are several ways to test on mobile devices:

### Method 1: Using ngrok (Recommended)

1. **Install ngrok**: Download from [ngrok.com](https://ngrok.com/) or install via package manager:
   ```bash
   # Using npm
   npm install -g ngrok
   
   # Using brew (macOS)
   brew install ngrok
   
   # Using chocolatey (Windows)
   choco install ngrok
   ```

2. **Start your local server** (as shown above)

3. **Create HTTPS tunnel**:
   ```bash
   ngrok http 3000
   ```
   (Replace 3000 with your server's port)

4. **Copy the HTTPS URL** from ngrok output (e.g., `https://abc123.ngrok.io`)

5. **Open the URL on your mobile device** - the app will work with full camera access!

### Method 2: Using localtunnel

```bash
# Install localtunnel
npm install -g localtunnel

# Start tunnel (replace 3000 with your port)
lt --port 3000
```

### Method 3: Using serveo.net

```bash
# No installation required
ssh -R 80:localhost:3000 serveo.net
```

## 🚀 GitHub Pages Deployment

Deploy your WebAR app for free with automatic HTTPS:

### Step 1: Create GitHub Repository

1. **Create a new repository** on GitHub
2. **Name it** (e.g., `my-webar-app`)
3. **Make it public** (required for free GitHub Pages)

### Step 2: Upload Files

**Option A: Using Git Command Line**
```bash
# Clone your repository
git clone https://github.com/yourusername/my-webar-app.git
cd my-webar-app

# Copy your index.html file to the repository
cp /path/to/your/index.html .

# Add, commit, and push
git add index.html
git commit -m "Add WebAR application"
git push origin main
```

**Option B: Using GitHub Web Interface**
1. Go to your repository on GitHub
2. Click **"Add file" > "Upload files"**
3. Drag and drop your `index.html` file
4. Click **"Commit changes"**

### Step 3: Enable GitHub Pages

1. **Go to repository Settings**
2. **Scroll down to "Pages"** section
3. **Under "Source"**, select:
   - **Source**: Deploy from a branch
   - **Branch**: main
   - **Folder**: / (root)
4. **Click "Save"**

### Step 4: Access Your App

1. **Wait 1-2 minutes** for deployment
2. **Your app will be available** at:
   ```
   https://yourusername.github.io/my-webar-app/
   ```
3. **GitHub Pages provides HTTPS automatically** - perfect for WebAR!

## 📱 How to Use the App

### Getting Started
1. **Open the app** in a mobile browser (Chrome/Safari recommended)
2. **Allow camera permissions** when prompted
3. **Print the Hiro marker** or display it on another screen
4. **Point your camera** at the marker to see the AR content

### Using the Control Panel
1. **Tap the gear icon (⚙️)** in the top-right to open controls
2. **Upload 3D models** using the file input
3. **Adjust transforms** with the sliders
4. **Toggle animations** with the buttons
5. **Upload and play audio** files
6. **Switch markers** (requires page reload)

### Supported File Formats
- **3D Models**: GLTF (.gltf), GLB (.glb), OBJ (.obj)
- **Audio**: MP3 (.mp3), WAV (.wav), OGG (.ogg)

## 🛠️ Technical Details

### Dependencies (CDN)
- **A-Frame v1.4.0**: WebVR/WebXR framework
- **AR.js v3.4.5**: WebAR library for marker tracking

### Browser Compatibility
- **iOS**: Safari 11.3+ (iOS 11.3+)
- **Android**: Chrome 67+, Firefox 68+
- **Desktop**: Chrome, Firefox, Safari, Edge (for development)

### Performance Optimizations
- **Efficient DOM manipulation** with minimal reflows
- **Resource cleanup** for uploaded files
- **Mobile-first responsive design**
- **Optimized A-Frame renderer settings**
- **Lazy loading** and **memory management**

### Security Features
- **Client-side only** - no data sent to servers
- **Proper URL cleanup** for uploaded files
- **HTTPS-ready** for production deployment

## 🎯 AR Markers

The app supports multiple AR markers:

### Hiro Marker (Default)
- **Download**: [Hiro Marker PDF](https://ar-js-org.github.io/AR.js/data/images/hiro.png)
- **Print size**: Recommended 5cm x 5cm or larger
- **Best results**: High contrast, flat surface, good lighting

### Kanji Marker
- **Download**: [Kanji Marker PDF](https://ar-js-org.github.io/AR.js/data/images/kanji.png)
- **Alternative marker** for variety

### Custom Markers
- Use the **AR.js Marker Training** tool to create custom markers
- Upload `.patt` files for custom patterns

## 🔧 Troubleshooting

### Camera Not Working
- **Check HTTPS**: WebAR requires HTTPS (except localhost)
- **Grant permissions**: Allow camera access in browser settings
- **Try different browsers**: Chrome and Safari work best

### Marker Not Detected
- **Improve lighting**: Ensure good, even lighting
- **Check marker quality**: Print clearly, avoid reflections
- **Distance**: Keep marker 20-50cm from camera
- **Angle**: Hold marker flat, avoid extreme angles

### Performance Issues
- **Close other apps** to free memory
- **Use newer devices** for better performance
- **Reduce model complexity** for uploaded 3D files
- **Check network connection** for CDN resources

### Audio Not Playing
- **User interaction required**: Tap play button after user gesture
- **Check file format**: Use MP3, WAV, or OGG
- **Volume settings**: Check device and app volume
- **HTTPS required**: Audio autoplay requires secure context

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## 📚 Resources

- [A-Frame Documentation](https://aframe.io/docs/)
- [AR.js Documentation](https://ar-js-org.github.io/AR.js-Docs/)
- [WebXR Device API](https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

---

**Happy AR Development! 🚀**
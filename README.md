# Robotics-club
Learn about robotics 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RoboLab — Physical AI & Autonomous Systems</title>
    <style>
        :root {
            --bg-dark: #0a0e17;
            --card-bg: #111827;
            --accent-cyan: #00f0ff;
            --text-main: #f3f4f6;
            --text-dim: #9ca3af;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { background: var(--bg-dark); color: var(--text-main); font-family: system-ui, sans-serif; line-height: 1.6; }

        header { display: flex; justify-content: space-between; align-items: center; padding: 1.5rem 5%; border-bottom: 1px solid #1f2937; }
        .logo { font-size: 1.5rem; font-weight: bold; color: var(--accent-cyan); }
        nav a { color: var(--text-dim); text-decoration: none; margin-left: 1.5rem; transition: 0.2s; }
        nav a:hover { color: var(--accent-cyan); }

        .hero { text-align: center; padding: 5rem 1rem; }
        .hero h1 { font-size: 3rem; margin-bottom: 1rem; }
        .hero p { color: var(--text-dim); max-width: 600px; margin: 0 auto 2rem; }

        .projects { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; padding: 2rem 5%; max-width: 1200px; margin: 0 auto; }
        .card { background: var(--card-bg); padding: 1.5rem; border-radius: 8px; border: 1px solid #1f2937; }
        .card h3 { color: var(--accent-cyan); margin-bottom: 0.5rem; }

        .btn { background: var(--accent-cyan); color: #000; padding: 0.75rem 1.5rem; border: none; border-radius: 6px; font-weight: bold; cursor: pointer; }
        .btn:hover { opacity: 0.9; }

        .telemetry { text-align: center; padding: 3rem 1rem; background: var(--card-bg); margin-top: 3rem; }
        #status { margin-top: 1rem; font-family: monospace; color: var(--accent-cyan); }
    </style>
</head>
<body>

    <header>
        <div class="logo">ROBO<span>LAB</span></div>
        <nav>
            <a href="#projects">Projects</a>
            <a href="#telemetry">Telemetry</a>
        </nav>
    </header>

    <section class="hero">
        <h1>Autonomous Robotics & Physical AI</h1>
        <p>Documenting hardware builds, computer vision pipelines, and ROS2 autonomous navigation projects.</p>
        <a href="#projects"><button class="btn">Explore Projects</button></a>
    </section>

    <section class="projects" id="projects">
        <div class="card">
            <h3>Humanoid Kinematics</h3>
            <p>Inverse kinematics solver implemented for 6-DOF robotic arm manipulation using ROS2.</p>
        </div>
        <div class="card">
            <h3>Autonomous Rover (SLAM)</h3>
            <p>LiDAR-based mapping and path planning using Cartographer and Nav2 navigation stack.</p>
        </div>
        <div class="card">
            <h3>Vision-Guided Sorting</h3>
            <p>Real-time target detection and spatial coordinate estimation using OpenCV & YOLOv8.</p>
        </div>
    </section>

    <section class="telemetry" id="telemetry">
        <h2>Live Robot System Link</h2>
        <p>Simulate ping response from edge node unit:</p>
        <br>
        <button class="btn" onclick="checkStatus()">Ping Autonomous Unit</button>
        <div id="status">STATUS: OFFLINE</div>
    </section>

    <script>
        function checkStatus() {
            const statusDiv = document.getElementById('status');
            statusDiv.innerText = "STATUS: ONLINE | Latency: 12ms | Battery: 94% | ROS2 Daemon: ACTIVE";
            statusDiv.style.color = "#00ff88";
        }
    </script>
</body>
</html>

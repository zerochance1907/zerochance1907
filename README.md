<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Sharva Jadhav: robot learning, voice agents and coding agents. ECSE at VIT Chennai, class of 2029. Co-founder, DieselHead."/>
</p>

I'm an Electronics and Computer Engineering student at VIT Chennai (class of 2029) and co-founder of DieselHead. I work on robot learning, Hinglish voice agents, and tools that check what coding agents actually did.

## Projects

### [Arm Playground](https://github.com/zerochance1907/arm-playground) · [live demo](https://zerochance1907.github.io/arm-playground/)

A simulated 4-joint robot arm, trained in PyTorch, running live in your browser. Drag the target or shove the arm and it recovers.

- **Result:** delivers the puck in 99.5% of 2,000 random simulated layouts, with the goal 10 to 30 cm away. The scripted controller it learned from managed 95%.
- **How:** PPO, with imitation learning to get pushing started. A test checks that the browser version matches the PyTorch one to within 1e-6.

### [LeadVaani](https://github.com/zerochance1907/leadvaani)

A studio for building and testing Hinglish voice agents. AI customers call the agent over simulated noisy phone audio, and every call is scored.

- **Result:** the agent starts speaking 1.1 to 1.6 seconds after you stop, down from 4.7 to 7 seconds.
- **How:** streamed speech recognition, language model and voice, built on Gnani's speech models.

### [Forgejury](https://github.com/zerochance1907/forgejury) and [Agent Forge](https://github.com/zerochance1907/agent-forge)

Agent Forge runs a team of coding agents that research an idea, debate it, build it three ways and review the result, all through files in git. Forgejury re-runs each build and compares what happened with what the agent claimed.

- **Result:** three full cycles completed. In the third, Forgejury failed a build that claimed 16 tests when 19 ran.
- **How:** Python, with every build isolated from the others. Forgejury has no dependencies and is tested on Linux, Windows and macOS.

### [Paper Playground](https://github.com/zerochance1907/paper-playground) · [open the gallery](https://zerochance1907.github.io/paper-playground/)

13 AI and robotics papers, including attention, diffusion, PPO and NeRF, as small demos that run the core idea in your browser.

### Games

- **[Emberwild](https://github.com/zerochance1907/emberwild)** ([play](https://zerochance1907.github.io/emberwild/)): a creature-bonding RPG in TypeScript and Phaser, with 36 creatures and 79 moves.
- **[Skyharbor](https://github.com/zerochance1907/skyharbor)** ([play](https://zerochance1907.github.io/skyharbor/)): a 3D airship exploration and trading game.
- **[Karna](https://github.com/zerochance1907/karna)** ([play](https://zerochance1907.github.io/karna/)): a Mahabharata action game made with Unity.

## Skills, and where to see them

| Area | What I use | See it in |
|---|---|---|
| Robot learning | PyTorch, PPO, imitation learning | [Training code](https://github.com/zerochance1907/arm-playground/blob/main/arm/train.py) |
| Voice agents | Streaming speech, Hindi-English text matching | [LeadVaani server](https://github.com/zerochance1907/leadvaani/blob/main/app.py) |
| Web apps and backend | Python, FastAPI, React, Docker, GitHub Actions | [14 merged pull requests](https://github.com/Celaidon/Nap-in-a-boat/pulls?q=is%3Apr+author%3Azerochance1907+is%3Amerged) on a team project |
| Browser games and 3D | TypeScript, three.js, Phaser | [Emberwild](https://github.com/zerochance1907/emberwild), [Skyharbor](https://github.com/zerochance1907/skyharbor) |

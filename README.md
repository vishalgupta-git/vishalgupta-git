# Hi, I'm Vishal

I'm an **AI Engineer (GenAI + Computer Vision)**. I build AI systems, measure them and run them in production.

Open to **full-time, contract and freelance** work, remote or with relocation from Lucknow, India.<br>
[Portfolio](https://vishalgupta-git.github.io) · [LinkedIn](https://www.linkedin.com/in/vishal-gupta-link) · [Email](mailto:vishalgupta0247@gmail.com) · [urvai.in](https://urvai.in)

## Projects

**[Urvai](https://urvai.in)** · live product, private code<br>
Turns audio, video, PDFs and YouTube links into notes, summaries and transcripts. I built it and run it alone. It has 200+ signups and its first paying customers. [How I built it](https://vishalgupta-git.github.io/urvai.html).
- Speech-to-text (WhisperX, pyannote) and OCR run on my own GPU; OpenAI writes the structured output.
- FastAPI, Celery/Redis and PostgreSQL, self-hosted on Proxmox. About 99% of jobs succeed, and transcription runs ~12× faster than real time.

**[PaperTrail](https://github.com/vishalgupta-git/PaperTrail)** · receipt image to validated JSON, fully local
- Started as OCR feeding an LLM, which got 55% of totals right. Sending the image straight to a vision-language model (Qwen2.5-VL) got 83% (15 of 18 CORD-v2 test receipts).
- Adding the OCR text back made it worse, so I dropped it. The cost is speed: ~113 s per receipt on CPU. [See the raw results](https://github.com/vishalgupta-git/PaperTrail/tree/main/results).

**[Agritech](https://github.com/vishalgupta-git/Agritech)** · answers sugarcane farming questions from government and research guides, fully local
- Focuses on Uttar Pradesh and shows the source passages with every answer. Built with LangChain, ChromaDB and Ollama.
- Search finds the right page for 18 of 20 English questions that weren't used to choose the setup, and for 15 of 20 in Hindi (the English-only model got 0). Answers are in English only.
- In a check of 10 answers against the guides, 8 were correct, 1 partly correct and 1 wrong. It can still mix up neighbouring pest entries, so [the README](https://github.com/vishalgupta-git/Agritech#limitations) says to check the source.

**[GwentTracker](https://github.com/vishalgupta-git/GwentTracker)** · [open the live app](https://vishalgupta-git.github.io/GwentTracker/)
- Reads a Witcher 3 save file in the browser and shows which Gwent cards are missing and where to find them. Nothing is uploaded.
- Built with Svelte and tested with Playwright, with a fix merged from an outside contributor.

## Work

**AI Engineer, UniConverge Technologies** · Jun 2025 – May 2026 · private code<br>
Joined as a Data Science Mentor, then moved to Computer Vision engineering on a surveillance project.
- Took a live workstation-monitoring pipeline from ~8–10 FPS to 30 FPS by running YOLO only inside selected areas and moving database writes off the video thread.
- Built CCTV face recognition on AWS (Kinesis Video Streams, YOLO, Rekognition, S3) with a FastAPI service for enrolling known faces.

## Tools

Python, FastAPI, PostgreSQL, Celery, Redis, Docker, AWS · LangChain, RAG, OpenAI API, Ollama · PyTorch, YOLO, OpenCV, WhisperX

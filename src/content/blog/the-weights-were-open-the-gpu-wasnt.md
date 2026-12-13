---
title: "\U0001F999 The Weights Were Open, the GPU Wasn't"
pubDate: '2026-12-12T20:10:11-05:00'
description: >-
  A new open-weight model release exposes the gap between license-open and
  hardware-accessible.
---
Alibaba put out the first open-weight release in its Qwen4 line this week, a 35-billion-parameter mixture-of-experts model under an Apache 2.0 license, and the discourse around it did what it always does: people reposted it as a win for openness, a counterweight to the handful of labs that keep their largest models locked behind an API. I went looking for the actual file size before I believed any of it, the way you check a nutrition label instead of the box art.

The model only activates about three billion parameters per token, which is the efficiency story everyone's excited about. But a sparse model still has to hold every expert in memory even if it's only using a sliver of them at once, and the smallest usable quantization of this thing needs something like twenty-four gigabytes of video memory just to load. The version Alibaba actually recommends wants closer to fifty. That's not a laptop. That's not even most desktops people call "gaming rigs."

I built a laptop eGPU setup a while back specifically so I wouldn't have to own a second computer. An eight-gigabyte card living in an external enclosure, plugged into the laptop over Thunderbolt when I need the extra horsepower, unplugged when I don't. It runs a small local model and a document retrieval setup just fine, the kind of thing people mean when they say "I run my own AI." It is nowhere close to being able to open this new one. Not at a reasonable quant, not with any amount of patience.

The honest counterargument is that none of this makes the license meaningless. Apache 2.0 means the weights are inspectable, fine-tunable, redistributable, free of the usage restrictions that come bundled with a lot of "open" releases that aren't actually open in any legal sense. For a startup or a research group with a rack of real GPUs, or for anyone willing to rent an H100 by the hour from a cloud provider, this is a *genuinely* different thing than being handed an API key and told to be grateful. You can inspect the thing. You can move it. You can retrain it on your own data without asking anyone's permission. That's not nothing, and people who've spent years fighting for exactly that kind of access are right to treat it as a real milestone.

But there's a second meaning of "open" that the license doesn't touch, and it's the one that actually mattered to me when I built a GPU into a box instead of buying a whole new machine. Open was supposed to mean I could run this myself, on hardware I already own, without asking a cloud provider for permission or a credit card number. On that definition, this release is open to exactly the people who had the least trouble with access in the first place: the labs, the well-funded teams, the person who already owns a forty-eight-gigabyte card for other reasons. Everyone else gets the same choice they had with the closed models, which is to rent someone else's compute and hope the billing doesn't surprise them.

I don't think Alibaba did anything wrong here. A sparse model at this scale was never going to fit in eight gigabytes, and pretending otherwise wouldn't make it so. What bugs me is the framing gap between "we released the weights" and "we made this accessible," two claims that get collapsed into one headline every time a model like this drops. The people who end up running it locally and the people who end up renting it from the same three providers as the closed alternatives are, increasingly, the same people either way. The license changed. The gate didn't move.

I'll probably end up renting the GPU hour just to see what the thing can actually do, which is its own small admission that owning the hardware was never really the plan.

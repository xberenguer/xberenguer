# xberenguer

I build small programs for small screens. My [Rust](https://github.com/xberenguer/stopwatch) and [Blood](https://github.com/xberenguer/stopwatch-blood) stopwatches run on the same round Waveshare ESP32-S3 display. You can follow a button press from source code to machine instructions, then see which pixels change.

[Project directory](https://xn--sg8hhb.ws/projects/) · [Display memory](https://xn--sg8hhb.ws/projects/waveshare/) · [Compiler walkthrough](https://xn--sg8hhb.ws/projects/blood-xtensa/)

## Build for the ESP32-S3

- **Fit a 466 × 466 display into a smaller buffer.** The [Rust renderer](https://github.com/xberenguer/stopwatch/tree/main/direct-boot) draws 16 rows at a time. Its pixel buffer takes 14,912 bytes instead of 434,312 for a whole RGB565 frame.
- **See how a compiler emits Xtensa instructions.** The [Blood compiler](https://github.com/xberenguer/stopwatch-blood/tree/main/native) targets the watch's subset of Blood. Compare the [firmware sizes](https://github.com/xberenguer/stopwatch-blood/blob/main/docs/comparison.json) or [replay the CPU tests](https://github.com/xberenguer/stopwatch-blood/tree/main/testing) without a board.
- **Use the same logic on different screens.** Compare the [Rust](https://github.com/xberenguer/blackjack-trainer) and [Blood](https://github.com/xberenguer/blackjack-trainer-blood) blackjack trainers for M5Stack StickS3, Waveshare 1.75C and the browser.

## Graphics and simulation

[Blood Lightning](https://github.com/xberenguer/blood-lightning) times a Wayland ASCII storm and keyboard backlight from the same clock. **Flashing light.** [Scenic Flight](https://github.com/xberenguer/scenic-flight) renders a landscape in Rust for the round display and [runs in your browser](https://xberenguer.github.io/scenic-flight/play.html).

For handheld simulations, see [Video Poker for Pi Zero](https://github.com/xberenguer/videopoker), [Phoenix Link](https://github.com/xberenguer/phoenix-link-confucius-say), the [StickS3 dual-boot launcher](https://github.com/xberenguer/blackjack-phoenix-link) and [Wanted Dead or a Wild](https://github.com/xberenguer/wanted-dead-or-a-wild).

## Hardware and tools

- [SeedLocker](https://github.com/xberenguer/SeedLocker) includes printable parts and editable CAD for a bead-pattern lid.
- [Seeder Fork](https://github.com/xberenguer/Seeder-Fork) documents the StickS3 and Waveshare ports of BitMaker's project.
- [GBA Image Builder](https://github.com/xberenguer/seedsigner-gba-builder) and [Dino](https://github.com/xberenguer/seedsigner-dino) are independent SeedSigner projects for Raspberry Pi Zero.
- [Firmware flasher](https://xn--sg8hhb.ws/flasher/) · [Source and release verification](https://github.com/xberenguer/website/tree/main/flasher)

### Reuse

My own original contributions are public domain where I control the rights. Use whatever helps, even a single example. Each project's existing licenses and credits still apply, including those for upstream code, artwork, fonts and other contributors' work.

# Research: sources/linux/sound/drivers/Makefile

## Purpose

`Makefile` maps generic ALSA driver configuration symbols to kernel objects and subdirectories. It defines one-object module composition for several virtual and generic drivers and descends into shared or hardware-specific driver subtrees.

## Important APIs/Data Structures

- Module object definitions include `snd-dummy-y := dummy.o`, `snd-aloop-y := aloop.o`, `snd-mtpav-y := mtpav.o`, `snd-mts64-y := mts64.o`, `snd-pcmtest-y := pcmtest.o`, `snd-portman2x4-y := portman2x4.o`, `snd-serial-u16550-y := serial-u16550.o`, `snd-serial-generic-y := serial-generic.o`, and `snd-virmidi-y := virmidi.o`.
- Conditional object entries use `obj-$(CONFIG_...) += ...` to build selected modules.
- `obj-$(CONFIG_SND) += opl3/ opl4/ mpu401/ vx/ pcsp/` descends into subdirectories whenever the ALSA core is enabled.

## Control Flow

The kernel build system evaluates `snd-*-y` composition variables, then adds module or built-in targets according to Kconfig symbols. For selected top-level generic drivers, one `.o` source builds one `snd-*` module. Subdirectories are always entered under `CONFIG_SND`; their own Makefiles decide which objects are emitted.

## Dependencies

- Consumes symbols from `sources/linux/sound/drivers/Kconfig`.
- Relies on Kbuild module naming conventions where `snd-aloop-y := aloop.o` plus `obj-$(CONFIG_SND_ALOOP) += snd-aloop.o` produces the `snd-aloop` module.
- Depends on subdirectory Makefiles for `opl3`, `opl4`, `mpu401`, `vx`, and `pcsp`.

## Integration Points

- Connects user Kconfig selections such as `SND_DUMMY` and `SND_ALOOP` to their implementation files.
- Ensures shared subtrees are visited so library symbols like `SND_MPU401_UART` can build even when the user-facing generic driver is disabled.
- Module names match Kconfig help text and module aliases used by driver source files.

## Risks

- A mismatch between Kconfig symbols and `obj-*` lines will silently omit selected drivers or build unwanted objects.
- Subdirectories gated only by `CONFIG_SND` rely on their internal Makefiles to avoid extra builds.
- Renaming source files or modules requires updating both composition variables and Kconfig help text.

## Test/Build Signals

- `make M=sound/drivers`-style builds should produce expected objects for each enabled symbol.
- All listed module names should appear only when their corresponding `CONFIG_SND_*` symbol is enabled.
- Build coverage should include `CONFIG_SND=y` with individual drivers disabled to verify subdirectory recursion is harmless.

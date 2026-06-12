# Research: sources/linux/drivers/accessibility/speakup/Makefile

## Purpose
This Makefile orchestrates the entire Speakup build: synthesizer backend objects, the composite `speakup.o` core, optional serial I/O support, and two generated headers used by the runtime keymap logic.

## Important APIs/Data Structures
- Backend object selection lines like `obj-$(CONFIG_SPEAKUP_SYNTH_...) += speakup_<backend>.o`.
- `obj-$(CONFIG_SPEAKUP) += speakup.o` plus the `speakup-y := ...` object list defining the core composite.
- Conditional extension `speakup-$(CONFIG_SPEAKUP_SERIALIO) += serialio.o`.
- Generated artifacts:
  - `mapdata.h` produced by host program `makemapdata`
  - `speakupmap.h` produced by host program `genmap`
- Build rules and clean list: `hostprogs`, `quiet_cmd_mkmap`, `quiet_cmd_genmap`, and `clean-files := mapdata.h speakupmap.h`.

## Control Flow
- Kbuild first selects synthesizer backend objects directly from configuration symbols.
- When `CONFIG_SPEAKUP` is enabled, it links the core from `buffers.o`, `devsynth.o`, `i18n.o`, `fakekey.o`, `main.o`, `keyhelp.o`, `kobjects.o`, `selection.o`, `spk_ttyio.o`, `synth.o`, `thread.o`, `varhandlers.o`, and optionally `serialio.o`.
- Before compiling `main.o`, the build must generate `mapdata.h` with `makemapdata` and then `speakupmap.h` with `genmap`.
- The dependency `$(obj)/genmap.o: $(obj)/mapdata.h` ensures the host-side generator itself is built against the generated map metadata.

## Dependencies
- Driven by symbols from [sources/linux/drivers/accessibility/speakup/Kconfig](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/accessibility/speakup/Kconfig:1).
- Uses source map input `speakupmap.map` and host-tool sources `makemapdata.c` and `genmap.c`.
- Depends on standard kernel host-program infrastructure for `hostprogs`.
- Ties directly into multiple runtime files in this subset, especially `genmap.c`, `buffers.c`, `devsynth.c`, `fakekey.c`, `i18n.c`, and `keyhelp.c`.

## Integration Points
- This is the central integration hub for Speakup's build graph: configuration, host tools, generated keymap headers, runtime core, and hardware backends meet here.
- `main.o` consuming `speakupmap.h` shows that runtime key binding behavior depends on the generated mapping pipeline rather than static hand-written tables.
- The backend list demonstrates that the core and each synth driver are built separately but share the same exported core symbols.

## Risks
- The generated-header pipeline is brittle if host tools or input map files change format; a failure there blocks the core build.
- Because `speakup.o` is a composite object, missing any needed object in `speakup-y` can cause subtle link or runtime failures.
- The build graph mixes target objects and host tools, so incorrect dependency declarations would be hard to diagnose.

## Test/Build Signals
- `clean-files` explicitly marks the generated headers as non-source artifacts, which is a clear build hygiene signal.
- A successful Speakup build should show `MKMAP` and `GENMAP` steps before compiling `main.o`.
- Backend objects appearing or disappearing with `CONFIG_SPEAKUP_SYNTH_*` provide direct evidence that Kconfig integration is working.

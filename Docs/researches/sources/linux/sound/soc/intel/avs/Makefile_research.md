# Research: sources/linux/sound/soc/intel/avs/Makefile

## Purpose
This Makefile defines the build composition for the Intel AVS ASoC driver, including core IPC/loader/topology/path/PCM support, platform-specific DSP operation files, tracing, optional debugfs/probes, and board support.

## Important APIs/Data Structures
- `snd-soc-avs-y` aggregates core objects such as `dsp.o`, `ipc.o`, `messages.o`, `core.o`, `loader.o`, `topology.o`, `path.o`, `pcm.o`, and `control.o`.
- Platform objects include `skl.o`, `apl.o`, `cnl.o`, `icl.o`, `tgl.o`, `mtl.o`, `lnl.o`, and `ptl.o`.
- `CFLAGS_trace.o := -I$(src)` supports trace header lookup by `define_trace.h`.
- Optional debug objects `probes.o` and `debugfs.o` are gated by `CONFIG_DEBUG_FS`.
- `obj-$(CONFIG_SND_SOC_INTEL_AVS)` builds `snd-soc-avs.o`; `obj-$(CONFIG_SND_SOC) += boards/` includes machine-board support.

## Control Flow
Kbuild combines all listed AVS objects into one module/built-in object when AVS is enabled. Debugfs/probe code is included only when debugfs is configured.

## Dependencies
The Makefile depends on Kconfig symbols `CONFIG_SND_SOC_INTEL_AVS`, `CONFIG_DEBUG_FS`, and `CONFIG_SND_SOC`. Source objects depend on the AVS headers and shared ASoC/HDA infrastructure.

## Integration Points
`apl.o` provides `avs_apl_dsp_ops` declared in `avs.h`. Board support under `boards/` is included through the ASoC build when sound support is enabled.

## Risks
Because platform-specific operation files are all linked into the AVS object, compile failures in one platform can break all AVS builds. Trace include path must remain correct for generated trace definitions. Debugfs-only symbols must be correctly guarded.

## Test/Build Signals
Successful builds with and without `CONFIG_DEBUG_FS` validate optional object gating. Link errors around `avs_*_dsp_ops`, trace symbols, or probe/debugfs functions indicate Makefile or conditional compilation issues.

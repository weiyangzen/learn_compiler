# Research: sources/linux/sound/soc/intel/avs/avs.h

## Purpose
This header defines the central Intel AVS driver interfaces: platform DSP operation vectors, platform descriptors, firmware-entry tracking, main `avs_dev` state, IPC message/context structures, helper macros, and cross-module function prototypes.

## Important APIs/Data Structures
- `struct avs_dsp_ops` abstracts platform-specific DSP power/reset/stall, interrupt, firmware loading, logging, coredump, and D0IX operations.
- `struct avs_spec` describes a platform name, ops table, minimum firmware version, core-init mask, attributes, SRAM layout, and HIPC register layout.
- `struct avs_dev` extends HDA bus state with DSP MMIO, firmware/hardware/module config, ID pools, firmware list, component/path lists, power counters, completions, work items, and debugfs trace state.
- `struct avs_ipc_msg` wraps request/reply headers and payloads.
- `struct avs_ipc` stores IPC serialization, completions, recovery work, and D0IX state.
- Macros include `avs_dsp_op()`, `avs_platattr_test()`, HDA/container conversion helpers, `AVS_S0IX_SUPPORTED`, and `AVS_IPC_RET()`.
- Prototypes cover DSP core control, IPC send variants, firmware/module/pipeline management, HDA/CLDMA loading, component registration, board registration, and sysfs groups.

## Control Flow
This header does not execute code, but it defines the control architecture used by the AVS driver. Core code calls `avs_dsp_op()` through the selected `avs_spec`; IPC users create `avs_ipc_msg` objects and send them through serialized helpers; topology/path code populates `avs_dev` module and path lists; platform files such as `apl.c` provide one `avs_dsp_ops` instance.

## Dependencies
It includes Linux debugfs/device/firmware/kfifo headers, HDA codec/register headers, ASoC component definitions, and AVS `messages.h` and `registers.h`. Many prototypes depend on types declared in topology, path, and message headers.

## Integration Points
Every AVS implementation file uses this header as the central contract. `apl.c` defines `avs_apl_dsp_ops` declared here. Loader, IPC, topology, PCM, board selection, sysfs, and control files share `struct avs_dev` and the declared APIs.

## Risks
`struct avs_dev` is large shared mutable state with multiple locks; callers must respect each lock's ownership. `avs_dsp_op()` assumes the selected platform ops table has a non-null function for the requested operation. `AVS_IPC_RET()` intentionally converts positive firmware errors to `-EREMOTEIO`; callers must not double-convert. Debugfs fields are conditional, so code must guard access with `CONFIG_DEBUG_FS`.

## Test/Build Signals
Build coverage comes from `CONFIG_SND_SOC_INTEL_AVS` and all AVS platform objects. Runtime signals include successful platform spec selection, IPC readiness, firmware boot, module/pipeline lifecycle, component registration, logging/coredump operations, and D0IX transitions.

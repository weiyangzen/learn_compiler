# Research: sources/linux/sound/soc/sof/sof-priv.h

## Purpose
This is the central private SOF core header. It defines core device state, IPC operation tables, debug flags, mailbox and IPC message structures, tracing and PM contracts, and many internal function prototypes shared across SOF core files.

## Important APIs/Data Structures
Key structures include `struct snd_sof_dev`, `struct snd_sof_ipc`, `struct snd_sof_ipc_msg`, `struct sof_ipc_ops`, `struct sof_ipc_pm_ops`, `struct sof_ipc_fw_loader_ops`, `struct sof_ipc_fw_tracing_ops`, `struct snd_sof_dfsentry`, and mailbox/power-state structures. It declares debug flags such as `SOF_DBG_VERIFY_TPLG`, mailbox IDs, DSP core constants, and SOF client helper prototypes guarded by `CONFIG_SND_SOC_SOF_CLIENT`.

## Control Flow
As a header, it orchestrates compile-time contracts rather than executing logic. Inline helpers route IPC receive handling and debug oops/stack printing through operation tables, while the large prototype set defines the call graph used by probe, firmware loading, IPC, topology, stream, debugfs, tracing, and client code.

## Dependencies
It depends on ALSA SoC, SOF firmware/IP C headers, list/mutex/workqueue primitives, debugfs, DMA, PM, and platform descriptor definitions.

## Integration Points
Nearly every SOF core implementation includes this header. It is also the place where SOF client support is made optional through inline stubs when client support is disabled.

## Risks
Because it exposes much of the SOF private data model, changes can have wide blast radius. Operation-table null checks must be kept consistent. Client stubs return success or no-op values, so callers must understand behavior when client support is not built.

## Test/Build Signals
Build coverage should include IPC3, IPC4, SOF client enabled/disabled, tracing enabled/disabled, and multiple bus wrappers. Runtime signals include successful SOF probe, topology load, IPC exchange, debugfs creation, and client registration.

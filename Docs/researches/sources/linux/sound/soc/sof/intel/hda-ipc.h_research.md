# Research: sources/linux/sound/soc/sof/intel/hda-ipc.h

## Purpose
This header defines common HDA IPC bit layout for compact messages and declares CannonLake sideband IPC helpers. It documents how primary and secondary registers map across cAVS 1.5 and cAVS 1.8+ IPC register layouts.

## Important APIs/Data Structures
Important constants include `HDA_IPC_MSG_COMPACT`, `HDA_IPC_RSP`, `HDA_IPC_TYPE_SHIFT`, `HDA_IPC_TYPE_MASK`, `HDA_IPC_TYPE(x)`, and `HDA_IPC_PM_GATE`. Secondary-register PM payload bits include `HDA_PM_NO_DMA_TRACE`, `HDA_PM_PCG`, `HDA_PM_PPG`, `HDA_PM_PG_STREAMING`, and `HDA_PM_PG_RSVD`. Declarations expose CNL IPC IRQ, send, and dump helpers.

## Control Flow
The header has no runtime flow. It supports `cnl.c` by defining how a compact PM_GATE IPC is encoded into the primary register and how PM flags are carried in the secondary register.

## Dependencies
The file depends on kernel bit macros and SOF/HDA consumers providing `struct snd_sof_dev` and `struct snd_sof_ipc_msg` declarations. It is coupled to the register semantics used by CNL sideband IPC code.

## Integration Points
`cnl_ipc_send_msg()` uses the compact-message constants to compress `SOF_IPC_PM_GATE` messages. CNL operation initialization exposes the declared IRQ/send/dump functions through platform ops.

## Risks
The bit assignments are register ABI. Incorrect shifts or masks would produce firmware-incompatible IPCs. The comments show the same logical fields map to different physical registers across cAVS generations, so consumers must use the right register set.

## Test/Build Signals
Build signals are successful compilation of CNL IPC code using these declarations and constants. Runtime validation is indirect: compact PM_GATE messages should transition D0I3 power state without mailbox payload and without IPC timeout.

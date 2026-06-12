# Research: sources/linux/drivers/remoteproc/mtk_common.h

## Purpose
This header defines shared MediaTek SCP remoteproc register offsets, bit definitions, state structures, SoC operation tables, cluster/core state, and internal helper prototypes used by `mtk_scp.c` and `mtk_scp_ipi.c`.

## Important APIs/data structures
`struct scp_run` carries firmware-ready state, firmware version, codec capabilities, and a waitqueue. `struct scp_ipi_desc` stores a handler, private pointer, and per-IPI mutex. `struct mtk_scp_of_data` is the SoC abstraction table for clock acquisition, pre-load setup, IRQ handling, reset, stop, address translation, mailbox register bits, IPI buffer offset, and memory sizing. `struct mtk_scp_of_cluster` tracks shared cluster registers, optional L1TCM, SCP core list, lock, and L2TCM refcount. `struct mtk_scp` is the per-core runtime state.

## Control flow
The header has no executable logic. It structures the control flow in the C files by letting match data select SoC-specific callbacks and by sharing cluster-level state across one or two SCP cores.

## Dependencies
It includes interrupt, kernel, platform-device, remoteproc, and public MediaTek SCP API headers. The public `scp_memcpy_aligned()`, `scp_ipi_lock()`, and `scp_ipi_unlock()` prototypes are implemented in `mtk_scp_ipi.c`.

## Integration points
`mtk_scp.c` uses the register constants and operation tables for firmware loading, reset, interrupt dispatch, and address translation. `mtk_scp_ipi.c` uses the shared buffer and IPI descriptor layout for exported IPI registration and sending APIs. Other MediaTek drivers receive `struct mtk_scp *` handles through public APIs and rely on these internal fields indirectly.

## Risks
Register offsets are SoC-specific and easy to misapply in match data. Shared cluster fields require correct locking around L2TCM power state. The `mt8186` macro name `MT8186_SCP_L1_SRAM_PD_p2` is lower-case in part but used consistently. Buffer sizing must stay synchronized with firmware expectations.

## Test/build signals
Build validation checks that both MediaTek SCP source files agree on structure fields and exported prototypes. Runtime validation appears through correct SoC match-data dispatch, SCP firmware-ready notification, IPI handler registration, and multi-core L2TCM reference counting.

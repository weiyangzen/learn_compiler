# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_qm_sync_object_regs.h

## Purpose
Defines the tiny sync-object sideband bank associated with the TPC0 configuration QM path. The two published registers expose a target address and a message payload, which strongly suggests a doorbell or synchronization-write primitive.

## Important APIs/Data Structures
The entire interface is two address macros: `mmDCORE0_TPC0_CFG_QM_SYNC_OBJECT_ADDR` and `mmDCORE0_TPC0_CFG_QM_SYNC_OBJECT_MESSAGE`. Together they form a minimal sync-object descriptor. The header exports 2 address macros over the range `0x400BADC`-`0x400BAE0`; representative entries are `mmDCORE0_TPC0_CFG_QM_SYNC_OBJECT_MESSAGE`, `mmDCORE0_TPC0_CFG_QM_SYNC_OBJECT_ADDR`.

## Control Flow
The likely sequence is to program the destination address first and then install the message or value that will be emitted when the queued sync operation executes.

## Dependencies
Depends on queue-manager submission logic and on the broader synchronization-object contract used by the Habanalabs runtime.

## Integration Points
Integrates with completion signaling or dependency release on the QM-backed TPC0 path.

## Risks
Two-register protocols are easy to misuse if write ordering matters or if software reuses stale addresses. Failures would surface as hangs or missing completions.

## Test/Build Signals
Build signal is trivial. Runtime signal is whether the expected synchronization side effect appears after the address/message pair is programmed.

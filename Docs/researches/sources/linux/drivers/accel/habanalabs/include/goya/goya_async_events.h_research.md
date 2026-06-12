# Research: sources/linux/drivers/accel/habanalabs/include/goya/goya_async_events.h

## Purpose
- Central async-event ID catalogue for the Goya device.
- Defines the numeric event identifiers used to classify hardware interrupts, error notifications, and status events across PCIe, TPCs, DMA, DDR, MMU, PLL, PSOC, thermal, fan, and queueing subsystems.

## Important APIs/Data Structures
- The single exported data structure is `enum goya_async_event_id`.
- The enum assigns explicit numeric IDs to event classes such as PCIe core/interface/PHY, TPC ECC/decode/kernel/perf events, MME events, DMA events, DDR ECC/parity events, MMU page-fault/permission events, PLL events, GPIO/thermal/fan events, and queue/command-queue events.
- Per-instance coverage is systematic for TPC0-TPC7 queue managers and command queues, which matches the block naming in the listed register-map headers.
- Boundary markers include `GOYA_ASYNC_EVENT_ID_LAST_VALID_ID = 1023` and `GOYA_ASYNC_EVENT_ID_SIZE`.

## Control Flow
- The enum has no runtime logic, but it defines control-flow branches in every consumer that decodes an async event stream.
- Explicit numeric assignments imply ABI or firmware contract stability matters; consumers can rely on values not just names.
- The dense grouping by subsystem suggests handlers can dispatch by range or by exact ID depending on how the runtime is written.

## Dependencies
- Compile-time dependency is only on standard enum support and include guards.
- Runtime consumers need event transport/delivery code elsewhere to receive these IDs from hardware or firmware.
- The enum depends conceptually on the device block inventory reflected in `goya.h` and the various register-map headers, but it does not include them directly.

## Integration Points
- Integrates with every subsystem that surfaces asynchronous fault or status events, including the TPC queue/config/router blocks represented in the listed headers.
- The presence of IDs like `GOYA_ASYNC_EVENT_ID_TPC4_QM`, `...TPC4_CMDQ`, `...TPC4_DEC`, and `...TPC4_KRN_ERR` provides the event-side complement to `tpc4_qm_regs.h`, `tpc4_cmdq_regs.h`, `tpc4_cfg_regs.h`, and `tpc4_rtr_regs.h`.
- PLL IDs complement `tpc_pll_regs.h`, and the per-TPC families complement the per-instance register maps.

## Risks
- Explicit numeric IDs create compatibility risk: reordering or renumbering would break any external producer/consumer contract.
- The enum mixes fault, status, environmental, and maintenance-style events, so handlers need careful classification rather than assuming all IDs mean the same severity.
- Sparse numbering means consumers must not treat `ID_SIZE` as a count of densely populated events.
- Because several subsystems have similar repeated naming patterns, copy/paste mistakes in switch tables are a realistic maintenance hazard.

## Test/Build Signals
- Build-time signal is successful compilation of code that references the enum constants.
- Runtime validation should include decoding representative events from multiple subsystems and verifying handlers map each numeric ID to the expected block/severity.
- Good regression coverage would assert a few sentinel numeric values for stable ABI-sensitive events such as specific TPC QM/CMDQ IDs and `LAST_VALID_ID`.

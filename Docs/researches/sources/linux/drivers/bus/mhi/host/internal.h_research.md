# Research: sources/linux/drivers/bus/mhi/host/internal.h

## Purpose
`internal.h` is the private contract for the MHI host stack. It defines the host-only execution-environment, power-state, and channel-transition enums; the ring/context/container structures used by the implementation; and the prototypes/macros that let `init.c`, `main.c`, `pm.c`, tracing, and controller glue share one state model.

## Important APIs/Data Structures
- Core host context containers are `struct mhi_ctxt`, `struct mhi_ring`, `struct mhi_cmd`, `struct mhi_event`, `struct mhi_chan`, `struct mhi_buf_info`, and `struct db_cfg`.
- Power-management modeling lives in `enum mhi_pm_state`, the bitmask constants like `MHI_PM_M0`, `MHI_PM_M3_ENTER`, `MHI_PM_SYS_ERR_PROCESS`, and helper predicates such as `MHI_REG_ACCESS_VALID()`, `MHI_DB_ACCESS_VALID()`, `MHI_PM_IN_ERROR_STATE()`, and `MHI_PM_IN_SUSPEND_STATE()`.
- Execution-environment and transition modeling uses `enum mhi_fw_load_type`, `enum mhi_ch_state_type`, `enum dev_st_transition`, the `MHI_EE_LIST`/`DEV_ST_TRANSITION_LIST`/`MHI_CH_STATE_TYPE_LIST` tables, and stringification helpers such as `TO_MHI_EXEC_STR()`.
- Internal entry points declared here include PM/state helpers (`mhi_tryset_pm_state()`, `mhi_pm_st_worker()`, `mhi_pm_suspend()`-adjacent helpers), register/doorbell helpers (`mhi_read_reg*()`, `mhi_write_reg*()`, `mhi_ring_*_db()`), event handlers, channel context helpers, and debugfs stubs.

## Control Flow
- This header does not execute logic, but it defines the state machine boundaries the implementation follows.
- `pm.c` uses the PM enums and transition bitmasks here to validate legal transitions before updating `mhi_controller->pm_state`.
- `main.c` and `init.c` rely on the ring and channel structs here to allocate rings, map buffers, queue TREs, process event rings, and drive channel reset/start/stop commands.
- The tracing header reuses the enum-list macros here so tracepoints and runtime string conversion stay synchronized with the state tables.

## Dependencies
- Includes `../common.h`, so it depends on the public MHI register definitions, public `struct mhi_controller` / `struct mhi_device` declarations, and packet-format helpers from the shared MHI layer.
- Pulls in kernel primitives indirectly through implementation files: DMA addresses, tasklets, wait queues, locks, and device-model types all appear in the private structs declared here.

## Integration Points
- Every file in `drivers/bus/mhi/host/` includes this header; it is the central coupling point between controller glue (`pci_generic.c`), setup (`init.c`), datapath/event handling (`main.c`), PM (`pm.c`), and instrumentation (`trace.h`).
- Because controller drivers fill fields inside `struct mhi_controller` that are later interpreted through these macros and structs, changes here directly affect all host transports using the MHI core.

## Risks
- The PM state values double as bit positions and semantic states, so incorrect additions or reordered enums would silently break `find_last_bit()`-based transition validation in `pm.c`.
- `struct mhi_chan` and `struct mhi_event` embed many concurrency-sensitive fields accessed under different locks; misuse by implementation code can corrupt ring pointers or callback state.
- Several helper macros encode policy, not just constants. A bad edit to predicates like `MHI_DB_ACCESS_VALID()` or `MHI_WAKE_DB_SET_VALID()` would alter runtime behavior globally.

## Test/Build Signals
- Build success requires that all implementation files agree with the prototypes and struct layouts here; mismatches show up as compile or link failures quickly.
- Trace output fidelity depends on the `*_LIST` macros remaining aligned with the real enums.
- Runtime validation signals include correct PM-state logging strings, correct EE-derived device creation, and correct gating of register/doorbell access in suspend and error paths.

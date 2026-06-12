# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_hw_arbiter.c

## Purpose
Programs the hardware arbitration tables that map worker threads and rings to services, and exposes a helper to disable arbitration threads.

## Important APIs/Data Structures
Exports `adf_init_arb`, `adf_update_ring_arb`, `adf_exit_arb`, and `adf_disable_arb_thd`.

## Control Flow
Init writes SAR and worker-thread mapping CSRs from hardware-data tables. Update recalculates per-ring arbitration based on transport configuration. Exit unwinds any allocator-owned state. `adf_disable_arb_thd` masks a thread mapping entry to stop traffic generation for selected paths.

## Dependencies
Uses transport internals, CSR write helpers, and hardware-provided arbitration metadata in `struct adf_hw_device_data`.

## Integration Points
Called during device bring-up/teardown in `adf_init.c`; the heartbeat fault injector can also disable arbiter threads to simulate liveness failure.

## Risks
Arbitration registers affect traffic routing globally, so a bad table can starve services or wedge the device. There is little defensive validation beyond the tables supplied by hardware-specific code.

## Test/Build Signals
Successful admin/transport startup and correct ring scheduling behavior are the main runtime signals.

# Research: sources/linux/drivers/misc/xilinx_tmr_manager.c

## Purpose
Implements the Xilinx TMR Manager platform driver. It initializes TMR recovery controls, registers MicroBlaze break-handler callbacks, exposes error count and break-unblock sysfs attributes, and clears fault registers during recovery.

## Important APIs/Data Structures
- `struct xtmr_manager_dev` stores mapped registers, cached control-register value, `xlnx,magic1`, error count, and physical base address.
- `xtmr_manager_init()` programs interrupt masks, reset/recovery controls, break delay, and registers callbacks through `xmb_manager_register()`.
- `xmb_manager_update_errcnt()` and `xmb_manager_reset_handler()` are callback targets for the MicroBlaze manager layer.
- Sysfs attributes `errcnt` and `dis_block_break` are attached through `xtmr_manager_dev_groups`.

## Control Flow
`xtmr_manager_probe()` allocates state, maps the first MMIO resource while retaining the physical start address, reads and validates `xlnx,magic1`, initializes the hardware, registers callback metadata with the MicroBlaze manager layer, and stores platform driver data. During a break/error event, the external MicroBlaze manager code can increment `err_cnt` and clear the fault flag register using the registered callbacks. Users can read `errcnt` or write `dis_block_break` to clear the cached block-break bit and update the control register.

## Dependencies
Depends on platform device probing, OF properties, MMIO accessors, sysfs device groups, and `asm/xilinx_mb_manager.h` for the registration interface that connects hardware recovery to MicroBlaze break handling.

## Integration Points
Matches device tree compatible `xlnx,tmr-manager-1.0`. Its integration is mainly with the architecture-specific MicroBlaze TMR manager support and with sysfs under the platform device for observability/control.

## Risks
There is no remove callback to unregister the MicroBlaze manager callbacks, so hot-unbind behavior depends on platform assumptions. `err_cnt` is a plain `u32` updated from callback context without explicit locking. The `dis_block_break` store parses a value but does not use it, so any valid hex write performs the unblock action.

## Test/Build Signals
Build requires the Xilinx MicroBlaze manager API and platform/OF support. Runtime signals include successful compatible-device probe, visible `errcnt` and `dis_block_break` sysfs files, callback invocation after injected TMR faults, FFR clearing during reset handling, and control-register updates when unblocking break.

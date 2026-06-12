# Research: sources/linux/drivers/i3c/master/dw-i3c-master.c

## Purpose
This driver implements the Synopsys DesignWare MIPI I3C master and a reusable common probe/remove path for platform wrappers such as AST2600.

## Important APIs/Data Structures
- Register definitions cover controller enable, command/response queues, FIFOs, DAT, SCL timing, IBI queues, interrupts, reset, PM, and quirks.
- `struct dw_i3c_cmd` and `struct dw_i3c_xfer` represent queued hardware commands.
- `struct dw_i3c_i2c_dev_data` stores each device's DAT index and IBI pool.
- `struct dw_i3c_master` is defined in the header and holds controller state, queue state, DAT cache, PM data, platform ops, and hotjoin work.
- `dw_mipi_i3c_ops` implements the I3C core master operations.
- `dw_i3c_common_probe()` and `dw_i3c_common_remove()` are exported for wrapper drivers.

## Control Flow
Common probe installs default platform ops when needed, maps registers, enables clocks/resets, requests IRQ, configures runtime PM, reads FIFO/DAT capabilities, applies match-data quirks, initializes hotjoin work, and registers the I3C master. Bus init resumes the device, runs the platform init hook, programs I2C/I3C timing based on bus mode, assigns the master's dynamic address, calls `i3c_master_set_info()`, configures interrupts, and enables the controller. Transfers allocate command arrays, check FIFO depth, write TX FIFO and command queue entries, wait for IRQ completion, and reset queues on errors/timeouts. DAA preloads free DAT entries with candidate addresses, sends ENTDAA, and registers newly assigned devices. IBI paths use generic IBI pools, DAT SIR reject bits, SIR reject masks, and IBI queue interrupts; hotjoin queues work that reruns DAA. Runtime suspend disables the controller, asserts reset, disables clocks, and selects sleep pinctrl; resume restores timing and DAT state.

## Dependencies
- I3C core and generic IBI helpers.
- Platform MMIO resources, clocks, optional reset, pinctrl PM states, IRQ, runtime PM, OF and ACPI match data.
- Optional platform hooks from `dw_i3c_platform_ops`.

## Integration Points
- Binds directly to `snps,dw-i3c-master-1.00a`, `altr,agilex5-dw-i3c-master`, and ACPI `AMDI0015`.
- Exports common probe/remove symbols used by `ast2600-i3c-master.c`.
- Exposes I2C devices through the I3C core's embedded I2C adapter.
- Provides hotjoin enable/disable and device NACK retry sysfs support through core callbacks.

## Risks
- Runtime PM state restoration is complex: timing registers, DAT entries, master address, interrupts, clocks, resets, and pinctrl must be restored consistently.
- IBI handling intentionally avoids checking one error bit because AST2600 PEC workaround can make it unreliable.
- DAT/free-position bookkeeping must stay synchronized across DAA, attach, reattach, detach, IBI request/free, and resume.
- Transfer completion is IRQ-driven; timeout recovery resets queues and resumes the controller.
- Quirk handling changes timing and may disable runtime PM for specific platforms.

## Test/Build Signals
- Build `CONFIG_DW_I3C_MASTER` for OF and ACPI configurations.
- Test pure and mixed bus timing, DAA, I2C and I3C transfers at FIFO limits, CCC get/set, hotjoin, IBI payloads, runtime suspend/resume, shutdown interrupt masking, and AMD/Agilex quirk paths.

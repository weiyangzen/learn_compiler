# Research: sources/linux/drivers/usb/dwc2/debugfs.c

## Purpose
`debugfs.c` creates optional diagnostic files for DWC2 controller state. It exposes configured parameters, hardware parameters, requested `dr_mode`, a register dump, and, when gadget or dual-role support is enabled, gadget state, FIFO state, endpoint queues, and USB test mode control.

## Important APIs/Data Structures
- Public lifecycle functions are `dwc2_debugfs_init` and `dwc2_debugfs_exit`.
- Gadget debugfs files use `testmode_fops`, `state_fops`, `fifo_fops`, and per-endpoint `ep_fops`.
- General files use `params_fops`, `hw_params_fops`, `dr_mode_fops`, and a `debugfs_regset32` named `regdump`.
- `dwc2_regs` is a large static `debugfs_reg32` table covering global, device, endpoint, host, channel, FIFO, and power-control registers.

## Control Flow
`dwc2_debugfs_init` creates a directory named after `dev_name(hsotg->dev)` under `usb_debug_root`, creates general parameter files, optionally creates gadget-specific files, allocates `hsotg->regset`, fills it with `dwc2_regs` and `hsotg->regs`, and registers `regdump`. On allocation failure it removes the directory. `dwc2_debugfs_exit` recursively removes the tree. Gadget test-mode writes parse text tokens, take `hsotg->lock`, and call `dwc2_hsotg_set_test_mode`. Endpoint display walks queued requests under the same lock.

## Dependencies
The file depends on Linux debugfs, seq_file, uaccess, spinlock APIs, local `core.h`, and `debug.h`. Gadget-specific debug nodes depend on `CONFIG_USB_DWC2_PERIPHERAL` or `CONFIG_USB_DWC2_DUAL_ROLE`. It reads many DWC2 registers through `dwc2_readl`, and uses device properties for `dr_mode`.

## Integration Points
The debugfs tree sits under the USB debug root and is tied to `hsotg->debug_root`. It integrates with gadget endpoint arrays (`eps_in`, `eps_out`), endpoint request queues, DWC2 parameter structures, hardware parameter discovery, and the register block. User-space developers can inspect or alter test mode through these files.

## Risks
Register dumping can trigger mode mismatch interrupts on some mode-specific registers; the file notes that such accesses are completed on the processor bus but ignored by the core. Test-mode writes accept string prefixes and map unknown strings to mode 0. Endpoint queue display exposes live request pointers and lengths for diagnostics. Debugfs creation does not check every file creation result, so partial diagnostic trees are possible.

## Test/Build Signals
Build with `CONFIG_DEBUG_FS=y` plus host/gadget/dual-role variations. Runtime signals include a debugfs directory for the DWC2 device, readable `params`, `hw_params`, `dr_mode`, `regdump`, and, in gadget-capable builds, `state`, `fifo`, `testmode`, and endpoint files. Writing `test_j`, `test_k`, `test_se0_nak`, `test_packet`, or `test_force_enable` should change the reported test mode when hardware/gadget state permits.

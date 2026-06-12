# Research: sources/linux/drivers/usb/dwc3/debugfs.c

## Purpose
`debugfs.c` implements DWC3 debugfs visibility and limited debug controls. It exposes a full register dump, global LSP debug data, current role mode, USB test mode, gadget link-state control, and per-endpoint FIFO/queue/TRB/register views.

## Important APIs/Data Structures
The static `dwc3_regs[]` table maps debugfs register names to DWC3 offsets using `struct debugfs_reg32`. `struct dwc3_ep_file_map` maps endpoint debug file names to file operations. Exported functions are `dwc3_debugfs_init()`, `dwc3_debugfs_exit()`, `dwc3_debugfs_create_endpoint_dir()`, and `dwc3_debugfs_remove_endpoint_dir()`.

Important debug files include `regdump`, `lsp_dump`, `mode`, `testmode`, `link_state`, and per-endpoint `tx_fifo_size`, `rx_fifo_size`, request/info/event queue counters, `transfer_type`, `trb_ring`, and `GDBGEPINFO`.

## Control Flow
`dwc3_debugfs_init()` allocates a regset, initializes the LSP selection to unselected, creates a root under `usb_debug_root`, and conditionally creates role and gadget control files based on Kconfig. Endpoint directories are added later by gadget endpoint setup through `dwc3_debugfs_create_endpoint_dir()`.

Read paths generally resume the controller with `pm_runtime_resume_and_get()`, take `dwc->lock` when touching registers or endpoint internals, read hardware through `dwc3_readl()`/`dwc3_core_fifo_space()`, format through `seq_file`, then drop runtime PM. Write paths copy a small user buffer, parse or match text commands, and update either debug state or controller state. `mode` writes queue `dwc3_set_mode()` only in OTG-capable configurations. `testmode` writes call `dwc3_gadget_set_test_mode()`. `link_state` writes validate device mode and speed before calling `dwc3_gadget_set_link_state()`.

## Dependencies
This file depends on Linux debugfs, seq_file, uaccess, runtime PM, spinlocks, USB chapter 9 test constants, and local DWC3 `core.h`, `gadget.h`, `io.h`, and `debug.h`. It assumes the core has initialized `dwc->regs`, `dwc->hwparams`, `dwc->debug_root`, endpoint TRB pools, and endpoint names.

## Integration Points
Core probe calls `dwc3_debugfs_init()` after core initialization and before mode init; core remove calls `dwc3_debugfs_exit()`. Gadget endpoint creation/removal calls the endpoint directory helpers. Debugfs `mode` integrates with DRD role switching; `testmode` and `link_state` integrate with gadget control operations; FIFO/queue files depend on core debug registers.

## Risks
Debugfs writes can alter hardware state, so runtime PM and locking must be correct. `mode` input uses prefix matching and ignores invalid strings by passing mode 0 to `dwc3_set_mode()`, which is mostly harmless but weak feedback. Register-dump coverage includes many indexed registers and assumes offsets are safe for the active IP/version. Per-endpoint `trb_ring` dumps all 256 TRBs and must not run after endpoint resources are freed. Debugfs is diagnostic-only, but stale or unsafe register access can still disturb low-power or disconnected hardware.

## Test/Build Signals
Build with `CONFIG_DEBUG_FS=y`, `CONFIG_USB_DWC3_DUAL_ROLE`, and gadget support to cover all files. Runtime checks include creation/removal of `/sys/kernel/debug/usb/<dev>/`, readable `regdump`, accurate `mode` and `link_state`, successful USB test-mode entry on gadget builds, stable endpoint directories during bind/unbind, and no PM imbalance after repeated debugfs reads.

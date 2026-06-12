# Research: sources/linux/drivers/usb/chipidea/debug.c

## Purpose
`debug.c` creates ChipIdea debugfs files for inspecting controller, gadget, OTG FSM, request, queue-head, port-test, and register state.

## Important APIs/Data Structures
Public functions are `dbg_create_files(struct ci_hdrc *ci)` and `dbg_remove_files(struct ci_hdrc *ci)`. Debug files include `device`, `port_test`, `qheads`, `requests`, optional `otg`, and `registers`. The file reads `struct ci_hdrc`, gadget driver fields, queue heads (`struct ci_hw_qh`), transfer descriptors (`struct ci_hw_td`/`td_node`), `struct otg_fsm`, and hardware registers.

## Control Flow
Show handlers use `seq_file` to print state. `port_test` has a write handler that copies a user-supplied mode, validates it, resumes the device, locks the controller, and calls `hw_port_test_set`. Queue-head and request dumps only produce detailed output in gadget role. Register dumps refuse access when the controller is in low-power mode. `dbg_create_files` creates a debugfs directory under `usb_debug_root`.

## Dependencies
It depends on debugfs, seq_file, user-copy helpers, runtime PM, USB gadget/OTG types, `ci.h`, `udc.h`, `bits.h`, and `otg.h`.

## Integration Points
`core.c` calls `dbg_create_files` at successful probe and `dbg_remove_files` during remove. OTG debug output appears only when `ci_otg_is_fsm_mode` is true.

## Risks
The debug dumps read live DMA structures under spinlock; output can be stale immediately after release and should be treated as diagnostic. Casting DMA addresses to `u32` truncates on wider DMA systems, matching historical debug formatting but limiting visibility. Debugfs creation errors are not checked, consistent with optional debug behavior.

## Test/Build Signals
Build signals require debugfs and gadget structures. Runtime signals include debugfs entries under the device name, valid port test writes, correct "not in gadget mode" messages outside gadget role, and no register access while `in_lpm`.

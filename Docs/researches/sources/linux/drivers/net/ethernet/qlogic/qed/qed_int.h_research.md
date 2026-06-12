# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_int.h

## Purpose
`qed_int.h` declares the interrupt, status block, IGU, CAU, and doorbell recovery interface used by QED core and protocol modules. It also defines IGU configuration bits, IGU command fields, coalescing state machine IDs, status block constants, and IGU CAM bookkeeping structures.

## Important APIs and Data Structures
- IGU PF/VF configuration macros define function enable, MSI/MSI-X, INT line, attention, single-ISR, SIMD, and parent PF bits.
- `enum igu_ctrl_cmd` and `struct igu_ctrl_reg` describe low-level IGU command register control fields.
- `enum qed_coalescing_fsm` selects RX or TX CAU coalescing state machines.
- `struct qed_igu_block` stores one IGU CAM line's status flags, vector, function id, PF/VF type, IGU SB id, and optional `qed_sb_info` back pointer.
- `struct qed_igu_info` stores the IGU CAM array, default status block id, status block usage counters, and PF/VF change permission.
- Public functions cover interrupt enable/disable, SISR read, SB init/setup/release, slowpath DPC, SB counts, post-ISR cleanup, attention clear behavior, SB debug, doorbell recovery, IGU CAM read/reset, callback registration, CAU status block setup, allocation/free/setup, timer resolution, and PGLUE attention handling.

## Control Flow
Consumers first read/reset IGU CAM information, allocate interrupt state, initialize status blocks, register slowpath callbacks, and then enable interrupts. During teardown, clients release status blocks, unregister callbacks, disable interrupts, and call interrupt free routines. CAU configuration is part of status block setup and can later be adjusted by `qed_int_set_timer_res`.

## Dependencies
The header includes Linux types and slab support plus `qed.h`. It depends on QED core structures such as `struct qed_hwfn`, `struct qed_ptt`, `struct qed_sb_info`, `struct qed_sb_cnt_info`, and `struct qed_sb_info_dbg`, as well as generated CAU/IGU HSI definitions pulled in by implementation users.

## Integration Points
Core initialization and shutdown use this header for interrupt lifecycle. Protocols use `qed_int_register_cb` to receive slowpath completions. LL2, Ethernet, storage, and SR-IOV paths use status block mapping helpers. The iSCSI start path calls `qed_get_igu_sb_id` to map CQs to IGU SB numbers.

## Risks
This header exposes raw status block ids and IGU mappings, so callers must distinguish driver SB ids from IGU SB ids. `QED_SP_SB_ID` is a sentinel and must not be released through normal client release. Misuse of timer resolution or CAU setup can affect interrupt moderation across queues. VF and PF ownership is encoded in mutable `qed_igu_block` flags.

## Test and Build Signals
Compilation checks that all users agree on status block and callback signatures. Runtime signals include valid IGU SB translations, successful callback registration, stable free status block counters, and working interrupt moderation after CAU configuration.

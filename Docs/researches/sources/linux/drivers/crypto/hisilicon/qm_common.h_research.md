# Research: sources/linux/drivers/crypto/hisilicon/qm_common.h

## Purpose
`qm_common.h` is the compact shared header for the HiSilicon queue-manager core. It defines the memory layouts for completion, event, and queue-context records exchanged with hardware and exposes a small set of helper APIs implemented in `qm.c`.

## Important APIs/Data Structures
- `struct qm_cqe`: CQ entry returned by hardware, including `cmd_id`, `sq_head`, `sq_num`, and status bits in `w7`.
- `struct qm_eqe`, `struct qm_aeqe`: one-word event records consumed by EQ/AEQ interrupt paths.
- `struct qm_sqc`, `struct qm_cqc`: submission/completion queue context records used when programming per-QP state through mailbox commands.
- `struct qm_eqc`, `struct qm_aeqc`: global EQ/AEQ context descriptors containing head/tail pointers, DMA base addresses, and control words.
- `qm_set_and_get_xqc()`: mailbox helper for reading or writing queue context objects.
- `hisi_qm_show_last_dfx_regs()`, `hisi_qm_set_algqos_init()`: debug/QoS helpers exposed to accelerator drivers.

## Control Flow
- The header itself has no runtime logic; its structs are consumed by `qm.c` in three main places:
- Mailbox programming paths fill `qm_sqc`, `qm_cqc`, `qm_eqc`, and `qm_aeqc` before sending them to hardware.
- Completion/event handlers cast DMA memory into `qm_cqe`, `qm_eqe`, and `qm_aeqe` while advancing CQ/EQ/AEQ state.
- Debug and QoS setup code calls the declared helper functions from accelerator-specific drivers after the shared QM layer is initialized.

## Dependencies
- Requires kernel integer/endianness types such as `__le16`, `__le32`, and the forward declaration of `struct hisi_qm` from `linux/hisi_acc_qm.h`.
- Paired tightly with `qm.c`, which supplies the function bodies and the register-level semantics for each structure field.

## Integration Points
- Included by the QM core and by accelerator drivers that need the queue-context definitions without pulling in the full QM implementation.
- Acts as the common contract between DMA buffer layouts and the mailbox/doorbell logic in `qm.c`.
- The QoS and debug helper declarations allow accelerator drivers to hook into generic QM features without duplicating structure definitions.

## Risks
- These structs model hardware-defined layouts, so field reordering, padding changes, or incorrect endianness handling would break mailbox or completion parsing immediately.
- The header deliberately exposes only raw fields, not semantic helpers, so every consumer must apply the same bitfield conventions consistently.
- `QM_DBG_READ_LEN` is duplicated in `qm.c`; divergence between header and implementation would be easy to miss.

## Test/Build Signals
- The header is small and architecture-neutral, but the use of little-endian typed fields signals that correctness depends on kernel DMA/endianness testing rather than pure compilation.
- The declared APIs map directly to exported/shared logic in `qm.c`, indicating this header is part of a broader reusable QM subsystem.

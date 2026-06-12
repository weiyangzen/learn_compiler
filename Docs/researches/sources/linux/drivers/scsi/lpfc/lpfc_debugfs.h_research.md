# Research: sources/linux/drivers/scsi/lpfc/lpfc_debugfs.h

## Purpose

`lpfc_debugfs.h` defines the constants, command encodings, helper structures, and trace masks used by the LPFC debugfs implementation. It is the public vocabulary shared between debugfs-producing code and the rest of the LPFC driver when `CONFIG_SCSI_LPFC_DEBUG_FS` is enabled.

The header does not implement debugfs behavior. Instead it fixes buffer sizes, index positions for parsed idiag commands, numeric opcodes, trace record layouts, and discovery trace mask bits that are consumed by `lpfc_debugfs.c` and by trace call sites elsewhere in the driver.

## Important APIs And Data Structures

The main helper macro is `lpfc_nvmeio_data(phba, fmt, arg...)`. With debugfs enabled it calls `lpfc_debugfs_nvme_trc()` only when `phba->nvmeio_trc_on` is set. Without debugfs support it compiles to `no_printk()`, preserving format checking without runtime tracing.

Core structures:

- `struct lpfc_debug` is the per-open debugfs file context: private pointer, operation type, generated buffer, and length.
- `struct lpfc_debugfs_trc` holds discovery or slow-ring trace entries: format string, three data values, sequence count, and timestamp.
- `struct lpfc_debugfs_nvmeio_trc` is the lighter NVME I/O trace entry: format string plus two 16-bit values and one 32-bit value.
- `struct lpfc_idiag_cmd` stores an idiag opcode and up to eight 32-bit arguments.
- `struct lpfc_idiag` stores the active idiag command, browse offset, and a private pointer such as the selected queue.
- `struct lpfc_rx_monitor_debug` stores the RX monitor debugfs private pointer and output buffer.

Important constant groups:

- Output buffer sizes: `LPFC_NODELIST_SIZE`, `LPFC_HBQINFO_SIZE`, `LPFC_NVMESTAT_SIZE`, `LPFC_CGN_BUF_SIZE`, and related sizes.
- PCI config and BAR access constants for idiag `pciCfg` and `barAcc`.
- Queue, doorbell, control-register, mailbox, and extent command encodings.
- Discovery trace masks such as `LPFC_DISC_TRC_ELS_CMD`, `LPFC_DISC_TRC_MBOX`, `LPFC_DISC_TRC_CT`, `LPFC_DISC_TRC_RPORT`, and `LPFC_DISC_TRC_NODE`.
- Queue dump type values `DUMP_IO`, `DUMP_MBX`, `DUMP_ELS`, and `DUMP_NVMELS`.
- DIF error injection selector values such as `writeGuard`, `readRef`, `InjErrLBA`, `InjErrNPortID`, and `InjErrWWPN`.

## Control Flow

This header shapes control flow indirectly. `lpfc_debugfs.c` uses the size constants when allocating snapshot buffers and when deciding how much data a read can emit. The idiag write paths parse user-provided tokens into `struct lpfc_idiag_cmd`, then use the opcode constants and argument index constants to validate and execute commands.

Trace control also flows from this header. Discovery trace call sites classify entries with the `LPFC_DISC_TRC_*` mask bits; `lpfc_debugfs_disc_trc()` compares those masks against the runtime module parameter before storing an entry. NVME I/O trace call sites use `lpfc_nvmeio_data()`, which either records data or becomes a build-time no-op depending on debugfs support and runtime trace enablement.

The non-`CONFIG_SCSI_LPFC_DEBUG_FS` branch deliberately narrows the API to only the `lpfc_nvmeio_data()` no-op macro. This lets call sites remain present while removing debugfs-only structures and command constants from non-debugfs builds.

## Dependencies

The header depends on LPFC core types indirectly through its structure fields and macros: `struct lpfc_hba`, `uint*_t` integer types, and debugfs routines implemented in `lpfc_debugfs.c`. It also assumes Linux kernel integer and no-op logging support for `no_printk()` in the disabled configuration.

The constants are tightly coupled to SLI4 hardware concepts: PCI interface types and BAR sizes, EQ/CQ/MQ/WQ/RQ queue classes, doorbell register classes, control register classes, mailbox dump formats, and SLI4 resource extents for VPI, VFI, RPI, and XRI.

## Integration Points

`lpfc_debugfs.c` is the primary consumer. It uses `struct lpfc_debug` for every ordinary debugfs file open, `struct lpfc_idiag` and `struct lpfc_idiag_cmd` for all idiag command state, and the command constants for argument validation and dispatch. It also uses `LPFC_DEBUG_TRC_ENTRY_SIZE` and the trace record structures to allocate and format circular traces.

Other LPFC source files integrate through the trace masks and `lpfc_nvmeio_data()` macro. They can record discovery or NVME trace data without embedding debugfs allocation or file-operation knowledge.

The DIF injection selector enum integrates with `debugfs_create_file_aux_num()` users in `lpfc_debugfs.c`, where the aux number selects which HBA injection field a read or write accesses.

## Risks

Many constants in this header must remain synchronized with `lpfc_debugfs.c` parsing logic. A mismatch in argument counts or index definitions can make debugfs commands reject valid input, read the wrong argument, or write the wrong hardware field.

Ring buffer sizes are expected to be powers of two by implementation code that uses bit masking. The implementation rounds module parameters down at runtime, but any future direct use of these sizes must preserve that invariant.

The `lpfc_nvmeio_data()` macro evaluates `phba` and trace arguments in a debugfs-enabled build only when tracing is enabled. Call sites should not depend on side effects in trace arguments because behavior differs between enabled, disabled, and runtime-off cases.

The idiag opcode namespace exposes dangerous diagnostic operations. The header makes those operations easy to invoke from a uniform command parser, so access permissions and build gating are part of the safety model.

## Test And Build Signals

Build coverage should include `CONFIG_SCSI_LPFC_DEBUG_FS=y` and disabled builds. The enabled build validates that all structures and constants match `lpfc_debugfs.c`; the disabled build validates that trace call sites still compile through the no-op macro.

Runtime validation is mostly through the implementation file: discovery trace masks should filter expected event classes, NVME trace toggling should allocate and dump records correctly, and idiag commands should reject malformed argument counts and out-of-range values.

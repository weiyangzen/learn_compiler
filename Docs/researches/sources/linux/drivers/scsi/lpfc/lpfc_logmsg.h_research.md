# Research: sources/linux/drivers/scsi/lpfc/lpfc_logmsg.h

## Purpose
Defines the lpfc driver's logging mask bits and common logging macros used across the Fibre Channel HBA driver. It centralizes verbose-category filtering, severity-based unconditional printing, debug ring capture, and vport-aware message prefixes.

## Important APIs/Data Structures
The main public symbols are the `LOG_*` bit masks, `LOG_ALL_MSG`, `lpfc_dmp_dbg`, `lpfc_dbg_print`, `lpfc_vlog_msg`, `lpfc_log_msg`, `lpfc_printf_vlog`, and `lpfc_printf_log`. The macros depend on `struct lpfc_hba`, `struct lpfc_vport`, `pcidev`, `brd_no`, `vpi`, `cfg_log_verbose`, and the kernel log-level strings such as `KERN_ERR`.

## Control Flow
Callers pass a log level, mask, format, and arguments. The lightweight `lpfc_vlog_msg` and `lpfc_log_msg` print if the mask is enabled by verbose logging or if the severity is warning/error or stronger. The `lpfc_printf_*` forms print for enabled masks or severe messages, optionally dump the driver's debug log when `LOG_TRACE_EVENT` is set, and otherwise preserve lower-priority messages through `lpfc_dbg_print` when verbose logging is disabled.

## Dependencies
Depends on Linux `dev_printk`, kernel log-level string layout, lpfc HBA/vport fields, and the external debug helpers declared in this header. It also relies on the driver convention that `pport->cfg_log_verbose` overrides `phba->cfg_log_verbose` when a physical port exists.

## Integration Points
Included by mailbox, memory, discovery, SCSI, NVMe, SLI, and other lpfc implementation files to gate operational traces. The category masks map directly to driver domains such as ELS, discovery, mailbox, link, FCP, NVMe, congestion management, encryption, and trace-event dump behavior.

## Risks
The severity test indexes `level[1]`, so it assumes standard kernel level strings and would be fragile for nonstandard level values. The macros dereference `vport`, `phba`, and `pcidev` directly, so callers must not use them before those objects are initialized. Because the macros evaluate some arguments inside conditional code, side effects in format arguments should be avoided.

## Test/Build Signals
Build coverage comes from any lpfc compilation unit including this header. Runtime validation should check that configured `cfg_log_verbose` bits emit expected category logs, severe messages print even without verbose masks, trace events call `lpfc_dmp_dbg`, and vport/HBA prefixes include board and VPI identifiers.

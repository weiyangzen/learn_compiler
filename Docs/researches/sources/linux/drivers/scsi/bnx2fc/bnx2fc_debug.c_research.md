# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_debug.c

## Purpose
`bnx2fc_debug.c` implements formatted debug-print helpers for I/O, target/session, and HBA/lport contexts. Each helper gates output on `bnx2fc_debug_level` and prefixes messages with useful object identifiers when available.

## Important APIs/Data Structures
Exported internal helper functions:

- `BNX2FC_IO_DBG(const struct bnx2fc_cmd *io_req, const char *fmt, ...)`: logs I/O-scoped messages with XID and SCSI host context when present.
- `BNX2FC_TGT_DBG(const struct bnx2fc_rport *tgt, const char *fmt, ...)`: logs target/session messages with FC port ID when present.
- `BNX2FC_HBA_DBG(const struct fc_lport *lport, const char *fmt, ...)`: logs HBA/lport messages through the SCSI host.

The implementation uses `struct va_format`, `va_list`, `shost_printk()`, `pr_info()`, `PFX`, and debug mask constants from `bnx2fc_debug.h`.

## Control Flow
Each function returns immediately unless its corresponding log bit is enabled in `bnx2fc_debug_level`. If enabled, it initializes varargs, wraps them in `struct va_format`, chooses `shost_printk()` when a valid object-to-host chain exists, otherwise falls back to `pr_info("NULL ...")`, then finalizes varargs.

## Dependencies
The file includes `bnx2fc.h`, which includes the debug header and all required kernel/SCSI definitions. It depends on the module-global `bnx2fc_debug_level` defined in `bnx2fc_fcoe.c`.

## Integration Points
These helpers are used throughout the driver for optional diagnostics. They integrate with SCSI host logging so messages are associated with the right host when possible, while retaining a fallback for partially constructed or torn-down objects.

## Risks
Debug logging runs in paths that may include interrupts, bottom halves, and teardown. The code avoids work when disabled, but enabled logging can add latency and expose races if callers pass objects whose lifetime is no longer protected. Fallback logging intentionally avoids dereferencing incomplete object chains.

## Test/Build Signals
Build signal is successful linking against `bnx2fc_debug_level`. Runtime signal is that setting debug mask bits produces context-rich logs without crashes for valid and NULL-ish objects. Format-string checking is provided by prototypes in `bnx2fc_debug.h`.

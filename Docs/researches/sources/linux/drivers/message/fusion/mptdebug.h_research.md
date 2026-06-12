# Research: sources/linux/drivers/message/fusion/mptdebug.h

## Purpose

`mptdebug.h` centralizes Fusion MPT debug bit definitions, conditional logging macros, and optional verbose frame-dump helpers. It lets each MPT protocol driver emit category-specific diagnostics controlled by `MPT_ADAPTER::debug_level`, the `mpt_debug_level` load parameter described in comments, sysfs debug-level writes, and whether `CONFIG_FUSION_LOGGING`/`MPT_DEBUG_VERBOSE` were compiled in.

## Important APIs and Data Structures

- Debug bit masks include generic, message-frame, SGE, event, init/exit/fail, task-management, domain-validation, reply, handshake, config, download, reset, SCSI, ioctl, FC, SAS, wide-SAS, and 36GB-memory categories.
- `MPT_CHECK_LOGGING(IOC, CMD, BITS)` conditionally runs a caller-provided command when logging is compiled in and the adapter debug bits match.
- Category macros such as `dprintk`, `dsgprintk`, `devtprintk`, `dtmprintk`, `dctlprintk`, `dfcprintk`, and `dsasprintk` wrap `MPT_CHECK_LOGGING`.
- Under `MPT_DEBUG_VERBOSE && CONFIG_FUSION_LOGGING`, inline helpers dump firmware download requests, put-message frames, firmware request frames, generic request/reply frames, request headers, task-management requests, and task-management replies.
- When verbose logging is not compiled, the dump helpers are empty macros while `dmfprintk` still maps to the message-frame bit.

## Control Flow

The common logging control path is macro-based:

1. A caller invokes a category macro with an IOC pointer and a command, usually a `printk(...)`.
2. If `CONFIG_FUSION_LOGGING` is off, the command is compiled as a do-nothing block.
3. If logging is on, `IOC->debug_level & BITS` gates the command.
4. Verbose dump helpers perform an additional runtime category check before iterating over frame words and printing little-endian-normalized values.

## Dependencies

The file assumes `MPT_ADAPTER` has already been declared, which is why `mptbase.h` includes it after defining the adapter type. It depends on kernel `printk`, endian conversion helpers, and the request/reply frame sizing fields in `MPT_ADAPTER`.

## Integration Points

- `mptbase.h` includes this header and exposes the macros to the protocol drivers.
- `mptctl.c` uses `dctlprintk`, `dtmprintk`, `dfailprintk`, `devtverboseprintk`, `DBG_DUMP_FW_DOWNLOAD`, and `DBG_DUMP_TM_REQUEST_FRAME`.
- `mptfc.c` uses FC, task-management, event, and generic debug macros.
- `mptlan.c` has its own local LAN debug macros in `mptlan.h`, but it also inherits these base macros through `mptbase.h`.
- The comments document sysfs and module-parameter control points for debug levels.

## Risks

- Macro arguments can include arbitrary commands, so callers must avoid side effects that should run when logging is disabled.
- Verbose dump helpers assume frame buffers contain enough words for fixed dump lengths or message-length-derived loops.
- The macros dereference `IOC->debug_level`; null or stale IOC pointers are unsafe.
- Since many helpers compile to no-ops under common configurations, debug-only code paths may receive less build and runtime coverage.

## Test and Build Signals

- Build with and without `CONFIG_FUSION_LOGGING` to ensure both active and no-op macro paths compile.
- Build with `MPT_DEBUG_VERBOSE` to cover inline dump helper bodies.
- Runtime debug signals include setting adapter debug bits and observing category-specific `printk` output for ioctl, FC, reset, event, task-management, and frame dump paths.

# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_debug.h

## Purpose

`mpt3sas_debug.h` centralizes debug logging bit definitions, conditional print macros, and small inline dump helpers for MPT3SAS driver internals. It gives the rest of the driver a uniform way to gate debug output on `ioc->logging_level` and to print MPI message frames, reply frames, and config pages as little-endian dword streams.

## Important APIs/Data Structures

- `MPT_DEBUG_*` constants define bit positions for logging categories such as general debug, message frames, SG lists, events, event work tasks, init/exit, failures, task management, replies, handshakes, config, firmware download/upload, reset, SCSI, ioctl, SAS, transport, task-set-full, and diagnostic triggers.
- `MPT_CHECK_LOGGING(IOC, CMD, BITS)` is the base conditional macro. It executes `CMD` only when the adapter's `logging_level` contains the requested bit mask.
- Category wrappers such as `dprintk`, `dsgprintk`, `devtprintk`, `dewtprintk`, `dinitprintk`, `dexitprintk`, `dfailprintk`, `dtmprintk`, `dreplyprintk`, `dhsprintk`, `dcprintk`, `ddlprintk`, `drsprintk`, `dsprintk`, `dctlprintk`, `dsasprintk`, `dmfprintk`, `dtsfprintk`, `dtransportprintk`, and `dTriggerDiagPrintk` map readable names to individual logging bits.
- `_debug_dump_mf(void *mpi_request, int sz)` prints a message frame as `sz` 32-bit little-endian words.
- `_debug_dump_reply(void *mpi_request, int sz)` prints a reply frame in the same dword format.
- `_debug_dump_config(void *mpi_request, int sz)` prints config page contents in the same format.

## Control Flow

The logging macros are compile-time textual wrappers, so their runtime control flow is intentionally minimal: check `IOC->logging_level & BITS`, then execute the caller-supplied print expression. Callers often pass `ioc_info()`, `ioc_warn()`, or dump-helper calls as the command.

The dump helpers cast the supplied pointer to `__le32 *`, iterate `sz` dwords, convert each entry with `le32_to_cpu()`, print eight dwords per line, and finish with a newline. They do not validate the pointer or size; callers are responsible for passing valid driver-owned buffers.

## Dependencies

The header depends on the surrounding driver and kernel environment for `pr_info()`, `__le32`, and `le32_to_cpu()`. It assumes the first macro argument points to a structure with a `logging_level` field, which is the `struct MPT3SAS_ADAPTER` shape used throughout this driver. The individual logging bits are consumed by sysfs `logging_level` controls in `mpt3sas_ctl.c` and by debug print sites across the driver.

## Integration Points

- `mpt3sas_ctl.c` uses `dctlprintk`, `dtmprintk`, and dump helpers while handling ioctl, task-management, and timeout/debug paths.
- The `logging_level` sysfs attribute in `mpt3sas_ctl.c` lets operators toggle these bits at runtime.
- Other driver files can include this header to gate category-specific debug output without duplicating bit definitions.
- The dump helpers provide common formatting for MPI frames, making logs from different driver modules easier to compare.

## Risks

- `MPT_CHECK_LOGGING` is a multi-statement macro without a `do { } while (0)` wrapper. It is safe in common standalone-statement usage, but it can behave badly in unbraced `if/else` contexts.
- `dsastransport` references `MPT_DEBUG_SAS_WIDE`, but this header defines `MPT_DEBUG_TRANSPORT` and `MPT_DEBUG_SAS`, not `MPT_DEBUG_SAS_WIDE`. If that macro is used without another definition in scope, compilation would fail.
- Dump helpers can print arbitrary memory if called with an invalid size or pointer. They should remain limited to trusted driver buffers and debug paths.
- Extensive frame dumps can flood kernel logs and expose low-level command data when high debug bits are enabled.

## Test/Build Signals

Build signals include successful compilation of all call sites that use these macros, especially any `dsastransport` users that would require a definition for `MPT_DEBUG_SAS_WIDE`. Runtime signals include the `logging_level` sysfs attribute changing which debug messages appear, and debug frame dumps showing correctly grouped dword output when message-frame, reply, config, task-management, or ioctl debugging is enabled.

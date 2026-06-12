# Research: sources/linux/drivers/scsi/imm.h

## Purpose

This header provides version history, transfer-mode constants, parallel-port register accessors, tunables, and small helper declarations for the Iomega MatchMaker (`imm`) parallel-port SCSI driver. It is included by `imm.c` after `imm_struct` is declared, so it can reference that type in function declarations.

## Important APIs and Data Structures

- `IMM_VERSION` identifies the historical driver version.
- Transfer modes are defined as `IMM_AUTODETECT`, `IMM_NIBBLE`, `IMM_PS2`, `IMM_EPP_8`, `IMM_EPP_16`, `IMM_EPP_32`, and `IMM_UNKNOWN`.
- `IMM_MODE_STRING[]` maps mode constants to human-readable names for proc output and probe logging.
- Tunables include `IMM_BURST_SIZE`, `IMM_SELECT_TMO`, `IMM_SPIN_TMO`, `IMM_DEBUG`, and `IN_EPP_MODE()`.
- `CONNECT_EPP_MAYBE` and `CONNECT_NORMAL` define connection-mode arguments.
- Register accessor macros wrap low-level port I/O for data, status, EPP, FIFO, ECR, and control registers: `r_dtr`, `r_str`, `r_ctr`, `r_epp`, `r_fifo`, `r_ecr`, `w_dtr`, `w_str`, `w_epp`, `w_fifo`, `w_ecr`, and `w_ctr`.
- `imm_scsi_pointer()` returns command-private `struct scsi_pointer` storage using `scsi_cmd_priv()`.
- `imm_engine()` is declared for use across the C file's include ordering.

## Control Flow

The header does not implement runtime flow, but it defines the constants and register primitives used by the command phase machine in `imm.c`. The `w_ctr()` macro changes behavior when `CONFIG_SCSI_IZIP_SLOW_CTR` is enabled, selecting `outb_p()` for slower control-register writes. `imm_scsi_pointer()` is used throughout queueing, polling, abort, reset, and completion paths to track command phase and scatter-gather progress.

## Dependencies

The header includes common Linux kernel, module, I/O resource, delay, proc, block, scheduler, interrupt, low-level I/O, and SCSI host headers. It expects `imm_struct` to be visible before inclusion because it declares `imm_engine(imm_struct *, struct scsi_cmnd *)`.

## Integration Points

- Low-level register macros are the hardware access boundary for `imm.c`.
- Transfer-mode constants integrate module parameter parsing, autodetection, logging, proc display, and data transfer dispatch.
- `imm_scsi_pointer()` integrates SCSI command-private storage with the driver's phase machine.
- `CONFIG_SCSI_IZIP_SLOW_CTR` provides a build-time compatibility hook for slower control-port writes.

## Risks

- The header defines `IMM_MODE_STRING` as a `static` array in the header. It is safe with the current single includer but would duplicate storage if included from multiple C files.
- Register macros assume traditional parallel-port register layout and direct port I/O availability.
- The include ordering is fragile: moving `#include "imm.h"` before the `imm_struct` typedef in `imm.c` would break the `imm_engine()` declaration.
- Constants such as timeouts and burst size are tightly coupled to hardware timing and legacy device behavior.

## Test and Build Signals

- Compilation of `imm.c` validates the include-order contract and command-private helper.
- Build variants with and without `CONFIG_SCSI_IZIP_SLOW_CTR` exercise the `w_ctr()` macro selection.
- Runtime signals tied to this header include correct mode names in proc/log output, proper EPP-mode dispatch, and stable command phase tracking through `imm_scsi_pointer()`.

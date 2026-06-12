# Research: sources/linux/drivers/scsi/ppa.h

## Purpose
`ppa.h` supplies constants and low-level port access helpers for the Iomega PPA3 parallel-port SCSI driver. It documents the driver's legacy transfer modes and history, defines timing/burst limits, maps parallel-port registers to read/write macros, and declares the internal engine entry point used by `ppa.c`.

## Important APIs/Data Structures
- `PPA_VERSION` identifies the driver version string reported through the SCSI proc info path.
- Transfer mode constants are `PPA_AUTODETECT`, `PPA_NIBBLE`, `PPA_PS2`, `PPA_EPP_8`, `PPA_EPP_16`, `PPA_EPP_32`, and `PPA_UNKNOWN`.
- `PPA_MODE_STRING[]` provides human-readable names for the mode values.
- Timing and size constants include `PPA_BURST_SIZE`, `PPA_SELECT_TMO`, `PPA_SPIN_TMO`, `PPA_RECON_TMO`, and `PPA_DEBUG`.
- Port I/O macros `r_dtr`, `r_str`, `r_ctr`, `r_epp`, `r_fifo`, `r_ecr`, `w_dtr`, `w_str`, `w_epp`, `w_fifo`, `w_ecr`, and `w_ctr` abstract register offsets and optional slow control writes.
- `IN_EPP_MODE()`, `CONNECT_EPP_MAYBE`, and `CONNECT_NORMAL` classify transfer/connect behavior.

## Control Flow
The header itself does not run code, but its constants drive the `ppa.c` state machine. `ppa_init()` selects a mode from these definitions, `ppa_out()` and `ppa_in()` choose byte/nibble/EPP paths from `dev->mode`, connect logic uses `CONNECT_*`, and polling/selection loops use the timeout constants.

## Dependencies
- Includes kernel module, I/O resource, delay, proc, block, scheduler, interrupt, and SCSI host headers needed by the implementation.
- Includes `asm/io.h` for `inb()` and `outb()` register access.
- Assumes `ppa_struct` is already typedefed by the including C file; the final `ppa_engine()` declaration depends on that local type.

## Integration Points
- Included by `ppa.c` after `ppa_struct` is defined, making this a private driver header rather than a standalone public interface.
- `CONFIG_SCSI_IZIP_SLOW_CTR` changes `w_ctr()` from `outb()` to `outb_p()`, integrating compile-time hardware timing policy.
- `PPA_MODE_STRING[]` is used in status/probe logging and proc output.

## Risks
- Defining `PPA_MODE_STRING[]` in the header would create duplicate storage if included in more than one C file.
- The low-level register macros are untyped and assume the caller passes the correct base or high-base address.
- Timing constants and port access sequencing are hardware-sensitive; changing them can break old parallel-port chipsets.
- The header's dependency on a predeclared `ppa_struct` makes include ordering important.

## Test/Build Signals
- Build signals are successful compilation of `ppa.c` with the header after `ppa_struct` is declared and correct expansion of port I/O macros.
- Runtime signals are mode autodetection, expected mode strings in logs/proc output, and successful data transfer across nibble, PS/2, and EPP paths where supported.

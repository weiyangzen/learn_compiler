# Research: sources/linux/drivers/mtd/nand/raw/nand_legacy.c

## Purpose

`nand_legacy.c` contains the raw NAND core's fallback callback implementation for controllers that still use the legacy `cmdfunc`, `cmd_ctrl`, `read_buf`, `write_buf`, `dev_ready`, and `waitfunc` hooks instead of the newer `exec_op` operation parser. It provides default byte/buffer I/O, command/address sequencing for small- and large-page NAND, ready polling, feature-operation stubs, and validation/defaulting helpers.

## Important APIs/Data Structures

- `nand_legacy_set_defaults()` populates `chip->legacy` callbacks when a controller does not provide `exec_op`.
- `nand_legacy_adjust_cmdfunc()` switches the default command function from small-page `nand_command()` to large-page `nand_command_lp()` after `mtd->writesize` is known.
- `nand_legacy_check_hooks()` validates that legacy users provide `cmd_ctrl` when they depend on default command/select helpers.
- `nand_wait_ready()` and internal `nand_wait()` implement R/B or status-poll waits for command completion.
- Default data accessors include `nand_read_byte()`, `nand_read_byte16()`, `nand_write_byte()`, `nand_write_byte16()`, `nand_read_buf()`, `nand_write_buf()`, and their 16-bit variants.
- `nand_get_set_features_notsupp()` is an exported `-ENOTSUPP` stub for controllers that cannot implement ONFI SET/GET FEATURES.

## Control Flow

Initialization calls `nand_legacy_set_defaults()` only when `nand_has_exec_op(chip)` is false. It fills missing callbacks, chooses 8-bit or 16-bit buffer accessors from `NAND_BUSWIDTH_16`, and assigns the default wait/select functions. After geometry discovery, `nand_legacy_adjust_cmdfunc()` updates the command function for large-page chips.

Command dispatch flows through `nand_command()` for 512-byte page devices and `nand_command_lp()` for larger pages. Both functions drive command latch and address latch cycles through `chip->legacy.cmd_ctrl()`, adjust column addresses for 16-bit data cycles, emulate special commands such as READOOB where needed, and handle command-specific waits. Reads and reset may wait through `dev_ready`, status polling, `chip_delay`, or ONFI timing-derived tCCS delays.

Program and erase completion is handled by `nand_wait()`, which issues a status operation, then waits on either the R/B pin or repeated status reads. Panic/oops writes use busy-delay loops and watchdog touching rather than normal scheduling.

## Dependencies

This file depends on Linux delay, I/O accessor, jiffies, watchdog, and scheduling helpers, plus raw NAND internals declared by `internals.h`. It calls core raw NAND helpers such as `nand_read_data_op()`, `nand_status_op()`, `nand_exit_status_op()`, `nand_get_interface_config()`, `nand_get_sdr_timings()`, and `nand_controller_can_setup_interface()`.

## Integration Points

Legacy controller drivers integrate by filling `chip->legacy.IO_ADDR_R`, `IO_ADDR_W`, and `cmd_ctrl`, optionally overriding default data, selection, and wait callbacks. The functions installed here are consumed by the generic raw NAND scan and I/O paths whenever the controller has no `exec_op`. Manufacturer and ONFI paths also rely on `nand_legacy_adjust_cmdfunc()` before extended parameter-page reads that need large-page column operations.

## Risks

The legacy path is timing-sensitive because it manually sequences CLE/ALE/NCE bits and uses ad hoc delays when no ready pin is available. Column shifting for 16-bit devices must not affect opcodes that are defined as 8-bit transfers. The file also contains duplicated-looking source text around `nand_get_set_features_notsupp()` in this checkout; that is a build risk if it reflects the active source rather than an extraction artifact. Default helpers require `cmd_ctrl`, so partial legacy callback population can fail late unless `nand_legacy_check_hooks()` catches it.

## Test/Build Signals

Build signals are successful compilation of exported symbols `nand_wait_ready` and `nand_get_set_features_notsupp`, plus successful links from legacy controller drivers. Runtime signals include correct `nand_scan()` completion for non-`exec_op` controllers, successful READID/RESET/READ0/PAGEPROG/ERASE command sequences, and absence of `"timeout while waiting for chip to become ready"` warnings during normal I/O.

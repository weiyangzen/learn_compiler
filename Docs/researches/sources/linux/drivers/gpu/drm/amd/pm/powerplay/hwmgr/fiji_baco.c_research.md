# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/fiji_baco.c

## Purpose

`fiji_baco.c` implements Fiji-specific BACO enter and exit sequences using the common BACO command interpreter. It targets VI-era Fiji hardware with DCE 10, BIF 5, GMC 8.1, and SMU 7.1.3 register definitions.

## Important APIs/data structures

- `fiji_baco_set_state()` is the exported state-transition function.
- Static `baco_cmd_entry` tables cover GPIO quiesce, framebuffer request rejection, BCLK switching, PLL shutdown, BIF reference-clock request handling, BACO entry, BACO exit, and BIOS scratch cleanup.
- `clean_baco_tbl` clears BIOS scratch registers 0 through 15 after successful exit.

## Control flow

The function reads current BACO state via `smu7_baco_get_state()` and returns immediately if no transition is needed. Entry runs the setup tables in order, including Fiji-specific `clk_req_b_tbl`, and returns success only if the final entry table completes. Exit waits 20 ms to satisfy hardware regulator timing, runs the exit table, then clears scratch registers if exit succeeded.

## Dependencies

The file depends on Fiji-compatible register headers for GMC 8.1, BIF 5.0, DCE 10.0, and SMU 7.1.3. It includes `fiji_baco.h` and uses `baco_program_registers()` from `common_baco.c`.

## Integration points

Fiji hardware-manager code can expose this implementation through the shared PowerPlay BACO callbacks reached from `amd_powerplay.c`. It shares the SMU7 BACO state query path with CI and Polaris.

## Risks

The sequence is highly order-sensitive and includes indirect SMC register accesses. Some setup table return values are not checked before later tables run. Delay and wait behavior is delegated to the common interpreter, whose wait timeout is fixed at 5000 ms rather than the per-entry timeout field. Clearing all BIOS scratch registers may interact with firmware/debug expectations if called outside the intended exit path.

## Test/build signals

Build success requires the Fiji register headers and common BACO functions. Runtime signals include clean entry/exit BACO state reports, successful power-good waits, no invalid-command warnings, and correct post-BACO display/memory/SMU behavior.

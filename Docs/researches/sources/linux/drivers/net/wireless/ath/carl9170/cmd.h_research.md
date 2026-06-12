# Research: sources/linux/drivers/net/wireless/ath/carl9170/cmd.h

## Purpose
`cmd.h` declares carl9170 command helper APIs and provides inline helpers/macros for register writes, receive filter commands, CAB flush, and batched synchronous or asynchronous register write commands.

## Important APIs/Data Structures
- Function prototypes cover basic register access, echo, reboot, MAC reset, power-save, tally collection, beacon control, and command-buffer allocation.
- `carl9170_flush_cab` wraps `carl9170_bcn_ctrl` with `CARL9170_BCN_CTRL_DRAIN`.
- `carl9170_rx_filter` sends `CARL9170_CMD_RX_FILTER` with a little-endian filter value.
- `carl9170_regwrite_begin`, `carl9170_regwrite`, `carl9170_regwrite_finish`, and `carl9170_regwrite_result` implement scoped batched synchronous writes using `ar->cmd_buf`.
- `carl9170_async_regwrite_begin`, `carl9170_async_regwrite`, `carl9170_async_regwrite_flush`, `carl9170_async_regwrite_finish`, and `carl9170_async_regwrite_result` implement dynamically allocated asynchronous write batches.

## Control Flow
The batched synchronous macros create hidden local variables, collect register/value pairs until `PAYLOAD_MAX / 2`, flush through `carl9170_exec_cmd`, and stop early on error or when the device no longer accepts commands. The async macros allocate a `CARL9170_CMD_WREG_ASYNC` command buffer, append register/value pairs, flush through `__carl9170_exec_cmd`, and free any remaining command buffer at finish.

## Dependencies
- Includes `carl9170.h`, which provides `struct ar9170`, command buffer storage, command IDs, payload limits, and device-state helpers.
- Depends on firmware command payload layouts, little-endian helpers, and command transport functions.
- The macro APIs depend on being used as a structured begin/write/finish/result block.

## Integration Points
- MAC and PHY configuration code can use these macros to reduce USB command overhead when programming many registers.
- Receive filter updates can call the inline helper instead of manually building command payloads.
- Beacon/CAB management uses `carl9170_flush_cab`.

## Risks
- The scoped macros introduce hidden local names and labels; misuse outside the expected begin/finish pattern can produce confusing compile errors.
- Synchronous batching uses the shared `ar->cmd_buf`, so callers must serialize access according to the driver command rules.
- If the first group in a batched write fails, later writes are skipped and the specific failing register is not identified.
- Async batching must handle ownership correctly because `__carl9170_exec_cmd` may free the command buffer on success.

## Test/Build Signals
- Build coverage should include users of both synchronous and asynchronous register-write macro families.
- Runtime validation includes successful bulk register programming during MAC/PHY setup and no command attempts after the device stops accepting commands.
- Error-path tests should verify that failures propagate through `*_result()` and that partially filled batches are flushed or freed during `*_finish()`.

# Research: sources/linux/drivers/net/wireless/ath/carl9170/cmd.c

## Purpose
`cmd.c` implements basic carl9170 firmware command helpers for register access, echo testing, reboot/reset, beacon control, hardware tally collection, and power-save requests.

## Important APIs/Data Structures
- `carl9170_write_reg(struct ar9170 *ar, u32 reg, u32 val)` sends a `CARL9170_CMD_WREG` command with one register/value pair.
- `carl9170_read_mreg(struct ar9170 *ar, int nregs, const u32 *regs, u32 *out)` sends a multi-register `CARL9170_CMD_RREG` command and converts little-endian responses.
- `carl9170_read_reg` wraps `carl9170_read_mreg` for one register.
- `carl9170_echo_test(struct ar9170 *ar, u32 v)` verifies command transport by round-tripping a value through `CARL9170_CMD_ECHO`.
- `carl9170_cmd_buf` allocates a zeroed command object and initializes command ID/length.
- `carl9170_reboot`, `carl9170_mac_reset`, `carl9170_bcn_ctrl`, `carl9170_collect_tally`, and `carl9170_powersave` build and send specific firmware commands.
- `carl9170_collect_tally` updates `ar->tally` and current-channel `survey_info`.

## Control Flow
Most helpers format little-endian command payloads and call `carl9170_exec_cmd` or `__carl9170_exec_cmd`. Register reads reuse the output buffer as the request offset buffer, then replace it with converted results. Beacon, reboot, and power-save asynchronous commands allocate a command buffer and pass ownership to `__carl9170_exec_cmd` with `free_buf=true`. Tally collection divides firmware counters by `tick` and updates survey times in milliseconds.

## Dependencies
- Includes `<asm/div64.h>`, `carl9170.h`, and `cmd.h`.
- Depends on firmware command IDs and payload structures from `fwcmd.h` included through `carl9170.h`.
- Uses USB command transport functions declared in `carl9170.h`, kernel endian helpers, `do_div`, and wiphy logging helpers.

## Integration Points
- MAC/PHY/firmware setup code uses these helpers to read/write device registers and issue resets.
- Beacon management uses `carl9170_bcn_ctrl` and the `carl9170_flush_cab` inline wrapper in `cmd.h`.
- Survey/statistics reporting uses `carl9170_collect_tally`.
- Power-save work uses `carl9170_powersave` to tell firmware to sleep until TBTT or wake immediately.

## Risks
- `carl9170_read_mreg` deliberately aliases `out` as both request and response storage; callers must provide enough writable space and not pass read-only memory.
- Asynchronous command allocation uses `GFP_ATOMIC`; allocation failure must be propagated.
- Tally division skips updates when `tick` is zero, so callers should tolerate unchanged survey values.
- Error logging is rate-limited for register access failures, which can hide repeated low-level failures unless counters/logs are checked.

## Test/Build Signals
- Build coverage should include command helpers and all firmware command payload definitions.
- Runtime signals include successful echo test, register read/write, MAC reset, beacon control, tally updates, and power-save command completion.
- Error-path testing should cover command transport failure, allocation failure, and invalid echo responses.

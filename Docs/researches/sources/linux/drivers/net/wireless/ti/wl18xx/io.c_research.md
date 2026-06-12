# Research: sources/linux/drivers/net/wireless/ti/wl18xx/io.c

## Purpose
Provides 16-bit top-register read/write helpers on top of wlcore 32-bit register access for wl18xx top-level registers.

## Important APIs and Data Structures
- `wl18xx_top_reg_write(struct wl1271 *wl, int addr, u16 val)` updates either the low or high halfword of a 32-bit register using read-modify-write.
- `wl18xx_top_reg_read(struct wl1271 *wl, int addr, u16 *out)` extracts the requested halfword from a 32-bit register.

## Control Flow
Both helpers reject odd addresses with `WARN_ON` and `-EINVAL`. For 4-byte-aligned addresses they operate on the low 16 bits at `addr`; for 2-byte-offset addresses they access `addr - 2` and operate on the high 16 bits. All hardware access errors propagate immediately.

## Dependencies
- Uses wlcore register IO helpers `wlcore_read32` and `wlcore_write32`.
- Called after callers select the correct wlcore partition for top PRCM/ELP/SOC register access.

## Integration Points
`main.c` uses these helpers during clock setup, IRQ polarity configuration, and top-register programming. They isolate halfword addressing semantics from boot code.

## Risks
- Callers must set the correct partition; this helper does not do partition management.
- Read-modify-write can race if another context updates the same 32-bit register concurrently without higher-level serialization.
- Odd-address rejection prevents invalid halfword access but does not validate register ranges.

## Test/Build Signals
- Compile validation comes from `io.h` and `main.c`.
- Runtime signals include successful clock/PLL setup and IRQ inversion programming during boot.

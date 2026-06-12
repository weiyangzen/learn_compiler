# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_def.h

## Purpose
`zd_def.h` provides shared low-level definitions for the ZD1211RW driver: the device address type, debug print wrappers, debug assertions, and debug memory clearing.

## Important APIs and Data Structures
The main type is `typedef u16 zd_addr_t`, used for control, firmware, and EEPROM address spaces. The logging macros `dev_printk_f`, `dev_dbg_f`, `dev_dbg_f_limit`, and `dev_dbg_f_cond` prepend function names and compile to no-op debug forms when `DEBUG` is disabled. `ZD_ASSERT()` reports assertion failures and dumps the stack only in debug builds. `ZD_MEMCLEAR()` overwrites memory with `0xff` only in debug builds.

## Control Flow
There is no runtime control flow outside macro expansion. Callers use `dev_dbg_f*` for diagnostic paths and `ZD_ASSERT()` around invariants such as "chip mutex is held" or valid buffer sizing. In non-debug builds, most assertions and memory clearing disappear.

## Dependencies
The header includes Linux kernel, stringify, and device headers. It is included by USB, chip, RF, and MAC code either directly or through local headers.

## Integration Points
`zd_chip.c`, `zd_usb.c`, and `zd_rf.c` rely heavily on these macros to keep diagnostics consistent. The `zd_addr_t` alias is consumed by request structures in `zd_usb.h` and by register APIs in `zd_chip.h`.

## Risks
Debug-only assertions mean misuse of locked helpers or invalid assumptions can become silent behavior in production builds. Because `ZD_MEMCLEAR()` is debug-only, it should not be treated as a security wipe or required cleanup. The no-op debug macros cast `dev` to void but do not evaluate variadic arguments, so side effects must not be placed in debug-only arguments.

## Test/Build Signals
Build validation should cover both normal and `DEBUG` configurations. In debug builds, assertion failures around mutex ownership or address counts provide useful signals. In non-debug builds, the file should not generate unused-variable warnings from disabled debug paths.

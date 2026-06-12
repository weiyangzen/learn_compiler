# Research: sources/linux/include/uapi/linux/acct.h

## Purpose
`acct.h` defines the BSD process accounting record formats written by Linux when process accounting is enabled. It lets userspace accounting tools parse per-process exit records.

## Important APIs/Data Structures
The header defines compact accounting numeric types `comp_t` and `comp2_t`, command-name length `ACCT_COMM`, legacy `struct acct`, and newer `struct acct_v3`. Records carry flags, version, uid/gid, tty, start time, elapsed/user/system time, memory and I/O counters, page faults, swaps, exit code, command name, pid/ppid in v3, and byte-order markers. Flags include `AFORK`, `ASU`, `ACORE`, `AXSIG`, and `AGROUP`.

## Control Flow
The kernel writes one record when a process exits. Userspace readers determine record version and byte order, decode compact time and counter fields, then aggregate or report accounting data.

## Dependencies
It includes `linux/types.h`, `asm/param.h` for `HZ`, and `asm/byteorder.h` for byte-order encoding. Some fields differ under `__KERNEL__`, notably `acct_v3.ac_etime`.

## Integration Points
The ABI integrates kernel process-exit accounting with tools such as `lastcomm`, accounting daemons, and log parsers.

## Risks
Compact floating encodings lose precision. `ac_btime` is 32-bit seconds and has a 2106 range limit. Layout compatibility includes historical m68k padding and older 16-bit uid/gid fields.

## Test/Build Signals
Tests should confirm UAPI compilation, structure size/layout on supported architectures, correct endian marker interpretation, and parser compatibility with both legacy and v3 accounting files.

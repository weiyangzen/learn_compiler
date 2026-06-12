# Research: sources/linux/drivers/s390/char/ctrlchar.c

## Purpose
`ctrlchar.c` centralizes handling of special control-character sequences for s390 terminal drivers. It recognizes caret-prefixed input sequences and maps them to tty interrupt, EOF, suspend, or sysrq actions.

## Important APIs/Data Structures
The exported function is `ctrlchar_handle(const unsigned char *buf, int len, struct tty_struct *tty)`. When `CONFIG_MAGIC_SYSRQ` is enabled, `schedule_sysrq_work()` schedules a `struct sysrq_work` so sysrq handling runs from workqueue context.

The return contract uses `CTRLCHAR_NONE`, `CTRLCHAR_CTRL`, `CTRLCHAR_SYSRQ`, and `CTRLCHAR_MASK` from `ctrlchar.h`; control characters are combined with `CTRLCHAR_CTRL`.

## Control Flow
The handler only considers two- or three-character inputs. It accepts either ASCII `^` or the relevant converted EBCDIC codepage marker as the first character. With magic sysrq enabled, a three-character `^-X` sequence stores the sysrq key and schedules work. For two-character inputs, `^c`, `^d`, and `^z` map to the current tty's interrupt, EOF, and suspend characters.

## Dependencies
The file depends on tty special-character macros, ctype lowercase conversion, Linux sysrq support when configured, and workqueues for deferred sysrq execution.

## Integration Points
`con3215.c` and other s390 terminal drivers call `ctrlchar_handle()` while processing input. `defkeymap.c` also encodes related default accent/control mappings, so terminal input behavior is consistent across s390 character devices.

## Risks
The sysrq work item is global and explicitly marked racy in the source; concurrent sysrq sequences may overwrite the pending key. The accepted length range is intentionally narrow, so callers must pass complete control sequences rather than arbitrary streams. Changing mappings would affect established terminal behavior for administrative sessions.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_MAGIC_SYSRQ`. Runtime checks include `^c`, `^d`, and `^z` producing tty interrupt/EOF/suspend behavior, `^-<key>` invoking sysrq only when enabled, and ordinary input returning `CTRLCHAR_NONE`.

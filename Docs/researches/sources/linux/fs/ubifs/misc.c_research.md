# Research: sources/linux/fs/ubifs/misc.c

## Purpose

`misc.c` provides UBIFS logging helpers and assertion-action name lookup. It centralizes normal, warning, and error message formatting so messages consistently include the UBI device and volume identifiers, and error/warning paths include the current process and call-site return address.

## Important APIs/Data Structures

- `ubifs_msg()` emits normal UBIFS notices with `pr_notice()`.
- `ubifs_err()` emits UBIFS errors with `pr_err()`, the current PID, and `%ps` formatting of `__builtin_return_address(0)`.
- `ubifs_warn()` emits UBIFS warnings similarly with `pr_warn()`.
- `ubifs_assert_action_name()` maps `c->assert_action` to a string using the local `assert_names[]` table.

The functions accept `const struct ubifs_info *c` for `c->vi.ubi_num`, `c->vi.vol_id`, and assertion policy. Message formatting uses `struct va_format` and `va_list`.

## Control Flow

Each logging function starts a variadic argument list, fills `struct va_format`, calls the appropriate kernel print function, and ends the variadic list. `ubifs_assert_action_name()` performs an array lookup for the configured action.

## Dependencies

This file includes `<linux/kernel.h>` and `ubifs.h`. It depends on kernel printk APIs, `current->pid`, UBIFS assert action constants (`ASSACT_REPORT`, `ASSACT_RO`, `ASSACT_PANIC`), and `struct ubifs_info` volume metadata.

## Integration Points

The logging helpers are used throughout the listed UBIFS files for mount, recovery, replay, LPT, orphan, and master-node diagnostics. `ubifs_assert_action_name()` is declared in `misc.h` and can be used by assertion/debug code to present the configured assertion response.

## Risks

Because these helpers are used on error paths, they must be safe when called during mount and recovery. A null or partially initialized `struct ubifs_info` would make the volume prefix unsafe, so callers need valid UBIFS context. The assert action lookup has no local bounds check; it relies on `c->assert_action` being a valid enum/index. The source has stray-looking line-continuation backslashes after `va_end(args);` in two functions, so a build signal is useful for confirming the snapshot compiles as intended.

## Test/Build Signals

A kernel build is the main signal for format-string and enum coverage. Runtime signals are visible printk lines during clean mount, forced warning paths, and forced recovery errors. Assertion policy tests should verify that `ubifs_assert_action_name()` returns the expected names for report, read-only, and panic modes.

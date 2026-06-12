# Research: sources/linux/lib/vsprintf.c

## Purpose
`vsprintf.c` provides the kernel's core string formatting and scanning implementation. It implements C-style `sprintf`/`snprintf`/`sscanf` APIs, kernel-only `%p` extensions, numeric parsing helpers, pointer hashing policy, binary printf support, and safe buffer truncation semantics used by printk, procfs, sysfs, tracing, and many other subsystems.

## Important APIs and Data Structures
- Numeric conversion exports: `simple_strtoull()`, `simple_strtoul()`, `simple_strntoul()`, `simple_strtol()`, and `simple_strtoll()`.
- Formatting exports: `vsnprintf()`, `vscnprintf()`, `snprintf()`, `scnprintf()`, `vsprintf()`, and `sprintf()`.
- Binary printf exports under `CONFIG_BINARY_PRINTF`: `vbin_printf()` serializes arguments and `bstr_printf()` formats serialized arguments.
- Scanning exports: `vsscanf()` and `sscanf()`.
- Pointer controls: `no_hash_pointers`, `kptr_restrict`, `hash_pointers_finalize()`, `hash_pointers=` and `no_hash_pointers` early parameters, and the `debug_boot_weak_hash` early parameter.
- Core parser structures: `enum format_state`, `struct printf_spec`, and `struct fmt` encode decoded format state, flags, base, width, precision, and length modifier.

## Control Flow
String-to-number helpers normalize radix through `kstrtox` helpers, parse bounded digits, and update `endp`. Formatting starts in `vsnprintf()`, repeatedly calls `format_decode()`, copies literal spans, then dispatches to `number()`, `string()`, `pointer()`, or character/percent handling. `number()` builds reversed digits in a local buffer, applies sign, prefixes, precision, zero padding, and field width, then advances even when output is truncated so the return value remains the would-have-written length.

Pointer formatting routes through `pointer()`, which interprets `%p` suffixes for symbols, resources, ranges, bitmaps, addresses, UUIDs, devices, firmware nodes, dates, clocks, and escaped buffers. Default `%p` output is hashed via SipHash once the random key is available; restricted `%pK` obeys `kptr_restrict` and credential/IRQ-context checks. `vsscanf()` walks the format and input together, supports integer widths and qualifiers, `%c`, `%s`, restricted `%[...]`, `%n`, and integer bases, then stores converted results through the provided argument pointers.

## Dependencies
This file depends on kernel string, ctype, hex, math, kallsyms, siphash, random-notifier, credentials, RTC/time, device tree/property, networking address, resource, dcache, block-device, unaligned access, and `kstrtox` helpers. It also uses trace flag tables from `../mm/internal.h` and architecture page/byteorder definitions.

## Integration Points
The exported formatting APIs are the standard kernel formatting surface. Printk and trace users rely on `%p` policy here to avoid leaking kernel addresses. `hash_pointers_finalize()` integrates with boot-time SLUB debug policy. `subsys_initcall(vsprintf_init_hashval)` initializes the random pointer hash key. Binary printf integrates with tracing paths that store arguments separately from final text formatting.

## Risks
- Pointer formatting is security-sensitive; bypassing hashing, mishandling `%pK`, or exposing raw addresses can reduce KASLR and pointer confidentiality.
- The file contains many subsystem-specific `%p` extensions, so parser changes can silently break logging, tracing, procfs, or sysfs output.
- The subset source shows duplicated fragments around some switch cases and pointer-format code, which should be treated as a build-risk signal until compiled.
- `vsprintf()` and `sprintf()` intentionally lack buffer size limits and remain overflow-prone if called with undersized buffers.
- `vsscanf()` intentionally differs from libc for scansets, especially requiring field width and not supporting ranges.

## Test/Build Signals
- Build should validate the whole file with representative kernel configs, especially `CONFIG_BINARY_PRINTF`, `CONFIG_BLOCK`, 32-bit versus 64-bit, and pointer-hashing boot options.
- Tests should cover truncation return values, padding/precision/sign flags, integer length modifiers, `%p` suffixes, symbol/resource/address/UUID formats, NULL and error pointers, and restricted pointer behavior.
- Scanner tests should cover bounded numeric parsing, `%i` base detection, `%n`, `%c`, `%s`, scansets, width exhaustion, and invalid format early returns.

# Research: sources/linux/include/uapi/linux/binfmts.h

## Purpose
`binfmts.h` exposes small pieces of the executable-loading ABI: limits for `execve()` argument strings, the size of the binary-parameter probe buffer, and an auxiliary-vector flag that preserves `argv[0]` for interpreter execution.

## Important APIs/data structures
- `struct pt_regs;` is forward-declared for consumers that share prototypes involving register state.
- `MAX_ARG_STRLEN` limits one argument or environment string to `PAGE_SIZE * 32`.
- `MAX_ARG_STRINGS` caps the number of argument/environment strings at `0x7FFFFFFF`, fitting in signed 32-bit range.
- `BINPRM_BUF_SIZE` documents the size of `linux_binprm->buf` as 256 bytes.
- `AT_FLAGS_PRESERVE_ARGV0_BIT` and `AT_FLAGS_PRESERVE_ARGV0` define an auxiliary-vector flag for interpreter paths that should preserve the original `argv[0]`.

## Control flow
The header does not implement executable loading, but its constants drive exec-related decisions:
- `execve()` argument copying rejects individual strings longer than `MAX_ARG_STRLEN` and too many strings according to `MAX_ARG_STRINGS`.
- Binary format handlers rely on the first `BINPRM_BUF_SIZE` bytes of a candidate executable when probing magic bytes, scripts, ELF headers, or other loader formats.
- Interpreter loaders can observe `AT_FLAGS_PRESERVE_ARGV0` to decide whether to keep the original argument zero instead of replacing it with interpreter-specific text.

## Dependencies
- Includes `linux/capability.h`; in normal kernel/UAPI include flow this also supplies prerequisites such as page-size definitions needed by `MAX_ARG_STRLEN`.
- Uses `PAGE_SIZE` in a macro but does not define it locally.
- Does not define any concrete structures in this header.

## Integration points
- Integrates with `execve()` user-visible limits and error behavior.
- Integrates with binary-format handlers through the documented `linux_binprm->buf` size.
- Integrates with ELF/auxiliary-vector consumers through the `AT_FLAGS_PRESERVE_ARGV0` bit.
- User-space tools may include this header to mirror kernel argument-size and binary-probe constants.

## Risks
- `MAX_ARG_STRLEN` depends on `PAGE_SIZE`, so the numeric value varies with architecture page size.
- Treating `BINPRM_BUF_SIZE` as a complete file header would be unsafe for formats needing more data; it is only the fixed initial probe buffer.
- `MAX_ARG_STRINGS` is intentionally huge but still finite; arithmetic involving argument counts must avoid signed overflow.
- The preserve-argv0 flag is a bitmask value. Callers should test bits rather than compare whole flag words for equality.

## Test/build signals
- Compile tests should verify the header resolves `PAGE_SIZE` through the include chain used by UAPI consumers.
- Exec tests should cover too-long single strings, high argument counts, and interpreter execution with and without preserve-argv0 behavior.
- Binary-format tests should ensure probe code never reads past `BINPRM_BUF_SIZE`.
- ABI tests should assert that `BINPRM_BUF_SIZE` remains 256 unless all dependent loaders are intentionally updated.

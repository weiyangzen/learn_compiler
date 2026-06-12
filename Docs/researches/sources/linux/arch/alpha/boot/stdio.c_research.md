# Research: sources/linux/arch/alpha/boot/stdio.c

## Purpose
`stdio.c` provides a tiny standalone formatting library for the Alpha boot environment. It implements `strnlen`, `vsprintf`, and `sprintf` without depending on the full kernel/libc formatting stack.

## Important APIs/data structures
- `strnlen(const char *s, size_t count)`: bounded string length helper.
- `skip_atoi(const char **s)`: parses decimal width/precision values inside format strings.
- `number(...)`: core integer formatting routine handling base conversion, sign handling, width, precision, zero-padding, and prefixes.
- `vsprintf(char *buf, const char *fmt, va_list args)`: main formatter supporting `%c`, `%s`, `%p`, `%n`, `%o`, `%x/%X`, `%d/%i/%u`, `%%`, width/precision, and qualifiers `h/l/ll/L/Z`.
- `sprintf(...)`: varargs wrapper.
- Formatting flags: `ZEROPAD`, `SIGN`, `PLUS`, `SPACE`, `LEFT`, `SPECIAL`, `LARGE`.

## Control flow
`vsprintf()` walks the format string character by character. Literal bytes copy directly into the output buffer. On `%`, it parses flags, field width, precision, and length qualifier, selects a conversion path, fetches the appropriately typed argument, and delegates integer rendering to `number()` or string/character handling inline. `number()` converts the value into a temporary reverse-order digit buffer, then applies padding, sign, base prefix, and precision before appending it to the destination. `sprintf()` simply packages `va_list` setup and teardown.

## Dependencies
- Minimal kernel headers for `string` prototypes and `va_list` support.
- Local `do_div` macro for division/modulo on `unsigned long long`.

## Integration points
- Used by early boot console helpers that need formatting without the full kernel print subsystem.
- Matches enough of the kernel `vsprintf` contract to support SRM diagnostic output and parameter rendering.

## Risks
- Format support is intentionally incomplete compared with full kernel `vsprintf`; unsupported specifiers fall back to literal emission.
- There is no bounds checking on the destination buffer.
- Integer formatting relies on boot-time assumptions about `unsigned long long` division support and Alpha toolchain behavior.

## Test/build signals
- Its self-contained implementation makes compile success straightforward; behavioral confidence comes from early boot messages rendering correctly.
- Support for `%p`, `%n`, and width/precision parsing suggests it is expected to satisfy nontrivial boot diagnostics, not just fixed strings.

# Research: sources/linux/lib/test_fortify/write_overflow_field-memcpy.c

## Purpose
- Checks that `memcpy()` distinguishes field bounds and detects writing one byte past `instance.buf` even though the containing struct is larger.

## Important APIs/Data Structures
- `TEST` expands to `memcpy(instance.buf, large, sizeof(instance.buf) + 1)` inside the shared `do_fortify_tests()` body.
- The filename prefix makes `test_fortify.sh` expect the diagnostic or unresolved symbol `__write_overflow_field`.
- `small`, `large`, `small_src`, `large_src`, `instance.buf`, and `size` come from `test_fortify.h`.

## Control Flow
- Kbuild compiles this file as a standalone object with `-Werror`; the shared header initializes buffers and then expands `TEST`.
- If the compiler rejects the operation, the shell harness searches stderr for the expected fortify checker symbol.
- If the compiler accepts the object, the harness uses `nm` to confirm that the expected checker remains unresolved for later link failure.

## Dependencies
- Includes `test_fortify.h`, which provides the shared buffers, `struct fortify_object`, literals, and `do_fortify_tests()` wrapper.
- Built through `sources/linux/lib/test_fortify/Makefile` and checked by `test_fortify.sh` with the active compiler, kernel C flags, and `nm`.

## Integration Points
- The file is one negative compile test in the fortify selftest matrix; its filename prefix selects the expected unresolved fortify diagnostic symbol.
- It integrates with the kernel fortified string/memory helpers by deliberately presenting an object-size mismatch that should be diagnosed at compile time or link-time symbol inspection.

## Risks
- Because the source intentionally performs unsafe memory access, success means the compiler emits the expected fortify failure signal, not that the C operation is safe.
- Compiler diagnostics differ between GCC and Clang, so the shell harness must keep matching the expected fortify symbol rather than exact wording.

## Test/Build Signals
- A passing build writes a `.log` containing `ok: unsafe ... usage correctly detected` for this source.
- A failure is a successful object build without the expected unresolved fortify symbol, or a compile failure whose stderr does not name the expected fortify checker.

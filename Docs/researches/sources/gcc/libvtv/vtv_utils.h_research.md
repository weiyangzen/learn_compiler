# Research: sources/gcc/libvtv/vtv_utils.h

## Purpose

`vtv_utils.h` is the small shared utility header for GCC's VTV runtime. It collects the runtime's basic assertion/error macros, defines the protected-section annotation used to group sensitive VTV globals, and declares the low-level logging functions implemented in `vtv_utils.cc`. The header is intentionally minimal so VTV runtime code can include it without pulling in large dependencies.

## Important APIs/data structures

- `VTV_not_an_error()`: empty inline function, likely used as a no-op marker where a callable symbol is syntactically useful or where macros need a benign expression target.
- `#define VTV_error abort`: standardizes runtime fatal-error handling on `abort()`.
- `VTV_ASSERT(EXPR)`: unconditional assertion macro for runtime invariants; failed predicates terminate the process through `VTV_error()`.
- `VTV_DEBUG_ASSERT(EXPR)`: debug-only assertion that compiles to a runtime check when `VTV_DEBUG` is defined and to a no-op otherwise.
- `VTV_PROTECTED_VARS_SECTION` and `VTV_PROTECTED_VAR`: declare the ELF/section-name convention used to place “general VTV variables for protection” into `.vtable_map_vars`.
- Logging declarations:
  - `int __vtv_open_log(const char *name);`
  - `int __vtv_add_to_log(int log, const char *format, ...);`
  - `void __vtv_log_verification_failure(const char *, bool);`
- Included dependency `../include/vtv-change-permission.h`: this suggests adjacent runtime code can combine the section annotation with permission-changing support defined elsewhere.

## Control flow

The header itself contains almost no executable control flow, but it defines several control points that shape downstream runtime behavior. `VTV_ASSERT` expands directly into a conditional abort, so any including source can embed hard runtime invariant checks without function call indirection. `VTV_DEBUG_ASSERT` changes behavior at compile time based on `VTV_DEBUG`, producing either a real predicate test or a complete elision. `VTV_PROTECTED_VAR` has no runtime branch, but it affects linker/loader placement of annotated globals, which is a structural control mechanism for the VTV runtime's memory-protection scheme.

The declared logging APIs establish the expected flow for diagnostics: open a log target, append formatted messages, and use the specialized verification-failure path when the runtime detects an integrity problem.

## Dependencies

- `<stdlib.h>` for `abort()`.
- `../include/vtv-change-permission.h` for related VTV protection support.
- Implicit requirement for a visible `bool` type because `VTV_DEBUG_ASSERT` uses a C++-style cast form and `__vtv_log_verification_failure` takes `bool`. This header is therefore meant for compilation in the VTV runtime context rather than as a generic C header.
- Compiler support for GNU attributes because `VTV_PROTECTED_VAR` expands to `__attribute__((section(...)))`.

## Integration points

This header is an integration seam for the rest of `libvtv`. Any VTV runtime source that needs invariant checks, placement of protected globals, or logging includes this file instead of re-declaring those mechanisms. The section-name macro matters at link/load time because other runtime components and permission-management code can rely on `.vtable_map_vars` to identify the memory region that stores protected VTV state. The logging declarations couple the rest of the runtime to the heap-avoiding logger in `vtv_utils.cc`.

Because `VTV_error` is a macro alias rather than a function, downstream code can theoretically override or intercept behavior by redefining the macro before inclusion, but the intended in-tree integration appears to be direct use of `abort`.

## Risks

- The assertion macros are not wrapped in `do { ... } while (0)`, so they are statement-like macros with the usual parsing hazards if used in complex conditional contexts without braces.
- `VTV_ASSERT(EXPR)` expands to `if (!(EXPR)) VTV_error();`, which can create dangling-`else` surprises in poorly-braced caller code.
- The header assumes a compiler and language mode that support `bool` and GNU attributes; portability outside the GCC/libvtv build context is limited.
- `VTV_DEBUG_ASSERT` changes behavior materially by build mode, so code that accidentally depends on side effects inside `EXPR` would behave differently between debug and non-debug builds.
- The section-placement macro encodes a literal section name; toolchain or linker-script mismatches could silently break the intended protected-variable grouping.

## Test/build signals

- The include guard and compact dependency set suggest the header is meant to be shared broadly across the VTV runtime with low compile overhead.
- The use of GNU `section` attributes is a strong build signal that the surrounding toolchain must honor custom section placement.
- The `bool` parameter and cast in macros indicate the file is designed for the C++-compiled VTV runtime sources, consistent with the neighboring `.cc` implementation.
- No tests live in the header, so validation is indirect: successful `libvtv` builds, linker section layout checks, and runtime tests that trigger assertions/logging are the likely signals that the declarations and macros are functioning correctly.

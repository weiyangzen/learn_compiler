# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/spl_os_types.h

## Purpose

This header adapts SSPL code to the Linux kernel environment. It includes kernel type and utility headers, wraps kernel division helpers behind SPL names, defines small utility macros, and provides the `SPL_NAMESPACE()` symbol-prefix mechanism.

## Important APIs/Data Structures

- Division wrappers: `spl_div_u64_rem()`, `spl_div_u64()`, `spl_div64_u64()`, `spl_div64_u64_rem()`, and `spl_div64_s64()`.
- Utility macros: `spl_swap(a, b)` and `spl_min(a, b)`.
- Namespace macros: `SPL_PFX_`, `SPL_EXPAND2()`, `SPL_EXPAND()`, and `SPL_NAMESPACE(symbol)`.
- Kernel includes provide `uint32_t`, `uint64_t`, `bool`, memory allocation declarations, delay helpers, and KGDB declarations for SSPL users.

## Control Flow

- Inline division wrappers simply forward to Linux helpers such as `div_u64_rem()`, `div_u64()`, `div64_u64()`, `div64_u64_rem()`, and `div64_s64()`.
- `spl_swap()` performs a type-preserving temporary-variable swap using `typeof`.
- `SPL_NAMESPACE(symbol)` token-pastes the optional `SPL_PFX_` prefix with the requested symbol.

## Dependencies

- Includes `spl_debug.h`.
- Includes Linux kernel headers `<linux/slab.h>`, `<linux/kgdb.h>`, `<linux/kref.h>`, `<linux/types.h>`, `<linux/delay.h>`, and `<linux/mm.h>`.
- Depends on kernel-provided division helper functions and GNU C extensions such as `typeof`.

## Integration Points

- All SSPL public headers rely on this file for Linux integer/boolean types and namespace expansion.
- Fixed-point math calls the division wrappers to avoid open-coding kernel division operations.
- `SPL_NAMESPACE()` appears on public function declarations and definitions, allowing build-time symbol prefixing.
- Debug support is chained through `spl_debug.h` and Linux KGDB availability.

## Risks

- The namespace macro defaults to an empty prefix. If multiple SSPL variants are linked together, they must define `SPL_PFX_` consistently before including headers.
- `spl_swap()` evaluates each macro argument more than once as lvalues and should only be used with simple assignable expressions.
- Division wrappers do not guard against zero divisors.
- Broad Linux includes make this header kernel-specific and unsuitable for standalone userspace compilation without replacement shims.

## Test/Build Signals

- Build signal: successful inclusion confirms Linux kernel headers and division helpers are available.
- Namespace signal: builds that define `SPL_PFX_` should verify public symbol names are prefixed as expected.
- Unit signal: fixed-point math tests indirectly validate division wrapper behavior.
- Portability signal: attempts to reuse SSPL code outside the kernel will fail here first unless the OS abstraction is replaced.

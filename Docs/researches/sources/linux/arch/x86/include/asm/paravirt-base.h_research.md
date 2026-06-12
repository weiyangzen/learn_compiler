# Research: sources/linux/arch/x86/include/asm/paravirt-base.h

## Purpose
Defines the small baseline types and globals that all paravirtualization layers share before the larger `pv_ops` tables come into play.

## Important APIs/Data Structures
- `struct paravirt_callee_save` wraps function pointers that use the non-standard callee-save thunk convention expected by paravirt patch sites.
- `struct pv_info` carries platform identity plus the `io_delay` policy bit and, on XXL builds, the extra 64-bit user CS selector.
- `default_banner()`, `pv_info`, `paravirt_ret0()`, and `_paravirt_ident_64()` form the low-level exported surface other paravirt headers build on.
- `paravirt_set_cap()` becomes either a real capability-setup hook or a no-op depending on `CONFIG_PARAVIRT_SPINLOCKS`.

## Control Flow
This header is intentionally minimal. Runtime behavior is limited to reading `pv_info.io_delay` through `call_io_delay()` and optionally invoking the spinlock capability hook when that subsystem is enabled.

## Dependencies
- Includes: none.
- Configuration gates visible in this header: `CONFIG_PARAVIRT_XXL`, `CONFIG_PARAVIRT`, `CONFIG_PARAVIRT_SPINLOCKS`.
- Externally supplied state or entry points referenced directly: `extern struct pv_info pv_info`.
- Named types declared locally include `struct paravirt_callee_save`, `struct pv_info`.
- Callable surface visible from this header includes `default_banner`, `paravirt_ret0`, `_paravirt_ident_64`, `paravirt_set_cap`.

## Integration Points
- Included by `paravirt_types.h` and `paravirt.h` so those larger interfaces can talk about callee-save thunks and platform identity consistently.
- Acts as the place where native builds and paravirtualized builds converge on the same exported names.

## Risks
- The thunk wrapper type is ABI-sensitive; changing it breaks the inline asm in the higher-level paravirt call macros.
- Because `pv_info` is global state, mismatched expectations about fields like `io_delay` can change low-level timing or entry behavior early in boot.

## Test/Build Signals
- Build coverage should include native, `CONFIG_PARAVIRT`, and `CONFIG_PARAVIRT_XXL` variants.
- Runtime issues typically appear as broken patching, wrong banner/platform identification, or missing spinlock capability setup.

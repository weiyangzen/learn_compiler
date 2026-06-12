# Research: sources/linux/arch/x86/boot/compressed/misc.h

## Purpose
Defines the pre-decompression C environment used by the compressed boot stub. It suppresses kernel features that are unsafe this early, overrides address helpers for identity mappings, and centralizes declarations for console, SEV, TDX, EFI, paging, KASLR, and unaccepted-memory hooks.

## Important APIs/Data Structures
- Configuration guards disable paravirt, KASAN, and fortify paths that would introduce indirect calls or unsupported instrumentation.
- Macros `__pa`, `__va`, and `memptr` reshape generic kernel helpers to the stub’s identity-mapped address model.
- Console/debug interfaces `__putstr`, `__puthex`, `__putdec`, `error_put*`, and `debug_put*` expose the only early logging surface.
- Externs such as `choose_random_location`, `kernel_add_identity_map`, `cleanup_exception_handling`, `accept_memory`, and `sev_enable` define the major handoff points to other boot components.
- Inline stubs under `#else` blocks preserve call sites when EFI, SEV, ACPI, or unaccepted-memory support is compiled out.

## Control Flow
There is no runtime logic here; the file shapes compilation. Every compressed-boot C source includes it to inherit the restricted environment, then downstream code branches through the declarations and inline fallbacks provided here. The header also freezes which early facilities are treated as optional versus mandatory for callers.

## Dependencies
Pulls in boot protocol, ELF, paging, descriptor, ACPI, IO, TDX, and EFI headers, then overlays local `ctype.h` and `io.h`. Many declarations point at implementations elsewhere in the compressed boot tree or at EFI-stub symbols.

## Integration Points
Serves as the contract layer for the entire `boot/compressed` subtree. Files such as `misc.c`, `sev.c`, `pgtable_64.c`, and `tdx.c` all meet through the names declared here, so changing this header reshapes the whole early boot interface.

## Risks
Because this header deliberately diverges from normal kernel compilation rules, a missing declaration or an accidentally re-enabled feature can introduce invalid early-boot codegen. Some declarations target code outside the listed subset, so this file’s interface surface is larger than the immediately visible implementations.

## Test/Build Signals
Build success means the compressed boot sources compile without forbidden instrumentation or unresolved early-boot symbols. Runtime signal is indirect: callers either resolve to working helpers or to the intended no-op fallbacks under disabled configs.

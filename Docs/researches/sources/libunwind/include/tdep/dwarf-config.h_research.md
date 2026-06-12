# Research: sources/libunwind/include/tdep/dwarf-config.h

## Purpose
Dispatches `dwarf-config.h` inclusion to the correct architecture-specific header at compile time while avoiding symlinks that would create multiarch packaging conflicts.

## Important APIs/Data Structures
- A preprocessor `#if/#elif` chain selects one of the `tdep-<arch>/dwarf-config.h` files based on architecture macros such as `__aarch64__`, `__arm__`, `__mips__`, `__powerpc64__`, `__x86_64__`, `__riscv__`, and `__loongarch64`.
- Falls back to `#error "Unsupported arch"` when no known architecture matches.

## Control Flow
Compile-time control flow only. Exactly one architecture header is included, or compilation is stopped.

## Dependencies
- Depends on compiler-provided target macros.
- Relies on the presence of all referenced architecture-specific `dwarf-config.h` files in the include tree.

## Integration Points
- Serves as the generic include entry point for architecture-specific DWARF configuration across libunwind.

## Risks
- Missing architecture branches mean new targets fail at compile time until explicitly added.
- Macro detection must stay aligned with toolchain conventions.

## Test/Build Signals
- Build signal: every supported target macro set selects exactly one valid header.
- Negative signal: unsupported targets should fail immediately and clearly.

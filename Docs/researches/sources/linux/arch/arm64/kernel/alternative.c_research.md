# Research: sources/linux/arch/arm64/kernel/alternative.c

## Purpose
- Applies ARM64 runtime instruction alternatives for the core kernel, modules, and the vDSO.

## Important APIs/data structures
- `alternative_is_applied()` reports whether a CPU capability's alternatives have already been committed.
- `get_alt_insn()` rewrites branch and `adrp` immediates when replacement code moves relative to the original location.
- `__apply_alternatives()` iterates `struct alt_instr` ranges and patches either inline replacement sequences or callback-driven alternatives.
- `apply_alternatives_vdso()`, `apply_alternatives_all()`, `apply_boot_alternatives()`, `apply_alternatives_module()`, and `alt_cb_patch_nops()` provide the public entry points.

## Control flow
- Very early boot can call `apply_boot_alternatives()` using only the boot CPU's capabilities. Later `apply_alternatives_all()` patches the vDSO image and then stops the machine so CPU 0 can patch remaining kernel alternatives while other CPUs spin.
- `__apply_alternatives()` filters each alternative entry by requested cpucap mask and actual system capabilities, relocates PC-relative instructions if needed, writes through a linear alias for core text, and performs D-cache and I-cache maintenance.
- Module patching reuses the same machinery but skips cache maintenance because generic module code handles instruction cache flushing.

## Dependencies
- Depends on alternative metadata structures, ARM64 instruction decoders and encoders, cache maintenance, ELF section lookup for vDSO patching, stop_machine, and cpucap bitmaps.

## Integration points
- Central to ARM64 feature enablement and mitigation dispatch, because many assembly and C sequences are selected through alternative patching after CPU feature discovery.

## Risks
- PC-relative relocation is subtle; unsupported literal-using instructions intentionally trigger `BUG()` because silently patching them would be unsafe.
- The file patches live kernel text, so cache maintenance and stop-machine sequencing are correctness-critical.
- The applied-capability bitmap has to track both what was requested and what the final system capabilities allow, or later code can misread feature state.

## Test/build signals
- Boot logs print when boot or system-wide alternatives are applied.
- Build signal includes successful vDSO section parsing support and availability of the alt instruction tables from linker-defined symbols.

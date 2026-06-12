# Research: sources/linux/arch/powerpc/include/asm/asm-prototypes.h

## Purpose
Collects C prototypes for exported or cross-language PowerPC assembly symbols so modversioning and callers see the right signatures. It is a linkage contract between C and low-level runtime assembly.

## Important APIs/Data Structures
Notable declarations include `ucall_norets()`, `__opal_call()`, machine-check/tracing helpers, compiler runtime helpers like `__bswapdi2` and `__ashldi3`, transactional-memory hooks, and KVM guest entry/debug register helpers. Config gates provide an inline `ucall_norets()` fallback and no-op KVM TM helpers when features are disabled.

## Control Flow
Compile-time feature guards choose whether callers get real externs or inline fallbacks. The header itself does not execute logic, but it shapes how C code links to Ultravisor, OPAL, TM, and KVM assembly entry points.

## Dependencies
Depends on many architecture headers (`cacheflush.h`, `checksum.h`, `mmu_context.h`, `ultravisor-api.h`, etc.) for types and constants, plus config symbols like `CONFIG_PPC_POWERNV`, `CONFIG_PPC_SVM`, and `CONFIG_PPC_TRANSACTIONAL_MEM`.

## Integration Points
Integrated broadly across PowerPC platform, firmware, and virtualization code. It is especially important for exported asm symbols whose prototypes feed CRC generation and ABI checking.

## Risks
Prototype drift is the main hazard: a wrong declaration here can compile yet corrupt calling conventions or modversion CRCs. Feature-gated inline fallbacks also need to preserve the semantics expected by generic callers.

## Test/Build Signals
Build signals are clean modversion generation and no compiler warnings about incompatible declarations. Runtime signals are successful OPAL/Ultravisor/KVM/TM interactions on the configs that enable those paths.

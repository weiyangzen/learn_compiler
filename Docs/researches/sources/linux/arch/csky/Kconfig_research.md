# Research: sources/linux/arch/csky/Kconfig

## Purpose
This Kconfig fragment defines architecture-specific configuration switches, defaults, and capability selections for the assigned slice. Key symbols include CSKY, LOCKDEP_SUPPORT, ARCH_SUPPORTS_UPROBES, CPU_HAS_CACHEV2, CPU_HAS_FPUV2, CPU_HAS_HILO.

## Important APIs/Data Structures
Key named items: CSKY, LOCKDEP_SUPPORT, ARCH_SUPPORTS_UPROBES, CPU_HAS_CACHEV2, CPU_HAS_FPUV2, CPU_HAS_HILO, CPU_HAS_TLBI, CPU_HAS_LDSTEX. Configuration symbols: CSKY, LOCKDEP_SUPPORT, ARCH_SUPPORTS_UPROBES, CPU_HAS_CACHEV2, CPU_HAS_FPUV2, CPU_HAS_HILO, CPU_HAS_TLBI, CPU_HAS_LDSTEX.

## Control Flow
Control flow is menu-driven rather than imperative: the parser evaluates defaults, `select` edges, `depends on` clauses, and sourced fragments to derive the final configuration graph. Choice blocks force mutual exclusion for CPU model, page layout, or platform selection where only one branch can remain active.

## Dependencies
Dependencies are mostly symbolic through `select`, `depends on`, and `source`, which means behavior is coupled to the wider kernel configuration graph even though this worker only examined the listed fragment.

## Integration Points
Integration points are the config symbols CSKY, LOCKDEP_SUPPORT, ARCH_SUPPORTS_UPROBES, CPU_HAS_CACHEV2, CPU_HAS_FPUV2, CPU_HAS_HILO, which gate compilation flags, directory selection, and feature code elsewhere in the architecture subtree.

## Risks
Incorrect defaults or `select` relationships can enable incompatible features or hide required ones, producing confusing build or boot failures downstream. The file relies on memory-ordering or atomic-instruction semantics, so correctness depends on exact barrier placement and CPU feature assumptions. User-memory or privilege-boundary handling is visible here, which raises the risk of security-sensitive access-control regressions.

## Test/Build Signals
Validation comes from `make oldconfig/menuconfig` behavior plus successful compilation of the code paths gated by the declared symbols. Relevant configuration surface includes: CSKY, LOCKDEP_SUPPORT, ARCH_SUPPORTS_UPROBES, CPU_HAS_CACHEV2, CPU_HAS_FPUV2, CPU_HAS_HILO.

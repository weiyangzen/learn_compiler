# Research: sources/linux/arch/x86/boot/compressed/sev.h

## Purpose
Provides the tiny SEV-specific public interface needed by compressed boot callers. It exposes status queries, memory-acceptance helpers, and GHCB MSR accessors while collapsing cleanly to no-ops when AMD memory encryption is disabled.

## Important APIs/Data Structures
- `snp_accept_memory`, `sev_get_status`, and `early_is_sevsnp_guest` are the externally visible function declarations.
- Inline helpers `sev_es_rd_ghcb_msr` and `sev_es_wr_ghcb_msr` wrap raw GHCB MSR reads and writes through `struct msr`.

## Control Flow
When `CONFIG_AMD_MEM_ENCRYPT` is on, callers get declarations plus inline GHCB accessors; otherwise the same names become trivial stubs that report no SEV support and skip memory acceptance. That keeps higher-level code simple while preserving configuration-specific dead-code elimination.

## Dependencies
Depends on `asm/shared/msr.h` for `struct msr`, `raw_rdmsr`, `raw_wrmsr`, and the GHCB MSR number. Real implementations live in `sev.c`.

## Integration Points
Included by compressed-boot code that needs to query or manipulate SEV state without pulling in the full `sev.c` implementation. It is also the only direct GHCB MSR access surface shared with `startup/sev-shared.c`.

## Risks
The header intentionally exposes only low-level primitives, so misuse can bypass higher-level GHCB sequencing rules. Its stubbed-out configuration path also means callers must be prepared for `sev_get_status()` to return zero even when compiled into generic code.

## Test/Build Signals
Build signal is configuration-dependent inlining with no unresolved symbols. Runtime signal is indirect: callers should observe stable GHCB MSR reads/writes and correct no-op behavior on non-SEV kernels.

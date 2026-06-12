# Research: sources/gcc/libsanitizer/include/sanitizer/common_interface_defs.h

## Purpose
Provides the shared public ABI definitions used across multiple sanitizer runtimes. It standardizes calling conventions and exposes cross-tool helper APIs for reporting, unaligned memory access, container annotations, symbolization, weak hooks, fiber switching, and module lookup.

## Important APIs/data structures
The top-level data structure is `__sanitizer_sandbox_arguments`, which configures sandbox-aware coverage output. Other major API groups are report routing (`__sanitizer_set_report_path`, `_fd`, `_get_report_path`, `_report_error_summary`), unaligned load/store helpers, crash-state arbitration, contiguous-container annotation/verification helpers, stack trace and symbolization functions, death callback registration, string/memory comparison weak hooks, memory-profile dumping, fiber switch hooks, and `__sanitizer_get_module_and_offset_for_pc`. The macro `SANITIZER_CDECL` normalizes the public calling convention, and `__sanitizer_return_address()` abstracts compiler differences.

## Control flow
This header is declarative, but its comments define several protocols. Container annotations must be called when logical bounds move. Fiber switching is a two-step start/finish handshake around a stack transition. Symbolization writes one or more null-terminated frames into caller-provided buffers. Crash-state acquisition is intended to gate duplicate concurrent reports.

## Dependencies
Uses only standard integer/size headers to remain broadly includable. It is the foundational dependency for other public sanitizer headers such as ASan, HWASan, coverage, allocator, and DFSan interfaces.

## Integration points
This is the common API seam between sanitizer runtimes and external code. Container libraries, fuzzers, debuggers, embedders, and custom schedulers all rely on pieces of this header. HWASan's public fiber hooks mirror the same `__sanitizer_start_switch_fiber` / `finish` signatures declared here.

## Risks
The header collects many loosely related contracts, so ABI stability pressure is high. Several APIs rely on nuanced caller discipline, especially container annotation and fiber-switch sequencing. Because the header is shared, changes can ripple across multiple sanitizers even when only one runtime implements a specific call fully.

## Test/build signals
The Windows/non-Windows `SANITIZER_CDECL` split is a core cross-platform build signal. Container verification helpers and fiber APIs are especially test-worthy because their comments define behavioral contracts more precisely than the type signatures alone.

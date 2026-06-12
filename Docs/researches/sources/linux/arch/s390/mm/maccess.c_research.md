# Research: sources/linux/arch/s390/mm/maccess.c

## Purpose
Implements fault-avoiding and DAT-bypassing kernel-memory access helpers used for patching kernel text/data, copying from real memory, and translating `/dev/mem` accesses involving lowcore/prefix peculiarities.

## Important APIs/Data Structures
- `__s390_kernel_write()`: exported low-level writer that bypasses DAT and page-table write protection.
- `s390_kernel_write_odd()`: 8-byte aligned read-modify-write primitive built around `sturg`.
- `memcpy_real_iter()` and `memcpy_real()`: copy from real memory through a temporary one-page mapping.
- `/dev/mem` helpers `xlate_dev_mem_ptr()` and `unxlate_dev_mem_ptr()`.
- Boot-preserved mapping state: `__memcpy_real_area` and `memcpy_real_ptep`.

## Control Flow
Kernel writes serialize on `s390_kernel_write_lock`, repeatedly invoking `s390_kernel_write_odd()` to patch arbitrary byte ranges eight bytes at a time. Real-memory copies reuse a single page-sized alias: each chunk computes the target physical page, updates `memcpy_real_ptep` under `memcpy_real_mutex` if needed, and then streams bytes to an iterator. `/dev/mem` translation normally returns the direct virtual alias, but allocates a bounce buffer when reading absolute lowcore or swapped prefix pages so the caller observes stable contents.

## Dependencies
- s390 privileged instructions and lowcore abstractions.
- Generic iterator/uio interfaces and page-table primitives.
- CPU topology helpers for determining which CPU owns a swapped prefix page.

## Integration Points
- Supports text/data poking and other arch code that must write protected kernel memory.
- Used by low-level memory inspection paths such as `/dev/mem`.
- Bridges real-memory access needs without requiring a permanent mapping per page.

## Risks
- DAT-bypassing writes are inherently dangerous; incorrect callers can corrupt protected memory with no normal page-fault guardrails.
- The single-page real-memory alias is serialized globally, limiting concurrency and making lock correctness important.
- Lowcore/prefix handling is architecture-specific and depends on accurate owner detection for swapped prefix pages.

## Test/Build Signals
- Boot-preserved symbols indicate early-boot setup requirements outside this file.
- No selftests are defined here; validation is by successful text patching, real-memory reads, and `/dev/mem` behavior.
- Assembly-heavy helpers are sensitive to toolchain and instruction semantics more than to high-level unit coverage.

# Research: sources/linux/arch/s390/include/asm/kmsan.h

## Purpose
Adds s390-specific KMSAN metadata handling for lowcore addresses and provides a recursion-safe virtual-address validity helper.

## Important APIs/data structures
Important helpers are `is_lowcore_addr()`, `arch_kmsan_get_meta_or_null()`, and `kmsan_virt_addr_valid()`. The logic relies on `get_lowcore()` and `lowcore_ptr[]`.

## Control flow
If the queried address lies in lowcore, `arch_kmsan_get_meta_or_null()` manually resolves the CPU-specific lowcore prefix so different lowcores no longer alias the same `struct page` metadata. `kmsan_virt_addr_valid()` disables preemption around `virt_addr_valid()` to avoid scheduler recursion caused by RCU exit paths.

## Dependencies
Depends on lowcore layout, page helpers, generic KMSAN APIs, and MM zone logic. The special logic is excluded for modules.

## Integration points
Consumed by the sanitizer core so lowcore accesses on s390 get distinct metadata instead of collapsing across CPUs. It also participates in instrumented address-validity checks.

## Risks
Lowcore is unusual memory, so sanitizer support can easily recurse or alias incorrectly. The explicit preemption suppression trades scheduling guarantees for correctness under instrumentation, which is acceptable for KMSAN builds but still a subtle semantic choice.

## Test/build signals
Signals come from KMSAN-enabled builds/boots and sanitizer reports involving lowcore or `virt_addr_valid()` paths without recursive failures. The warnings in the code indicate this path exists specifically because generic assumptions were not safe enough.

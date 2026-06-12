# Research: sources/linux/arch/arm64/include/asm/kvm_types.h

## Purpose
Supplies the single arm64 KVM architecture constant that sizes memory-cache object batches used by KVM MMU allocators.

## Important APIs/Data Structures
The only exported contract is `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE`, set to 40.

## Control Flow
There is no executable flow. The header exists so generic KVM memory-cache code can ask each architecture how many objects to preallocate per cache batch.

## Dependencies
Depends only on generic KVM include ordering.

## Integration Points
Consumed by KVM MMU memory-cache code that allocates page-table and related objects in architecture-tuned batch sizes.

## Risks
Even a tiny constant like this affects allocation burst size and failure behavior during MMU operations. If it is too small, refill overhead rises; if too large, memory pressure and latency increase.

## Test/Build Signals
Signals are clean KVM builds and stable MMU cache refill behavior under stage-2 map/unmap pressure.

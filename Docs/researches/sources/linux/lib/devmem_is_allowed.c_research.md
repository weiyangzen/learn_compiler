# Research: sources/linux/lib/devmem_is_allowed.c

## Purpose
This file provides a generic `devmem_is_allowed()` policy for `/dev/mem` physical page access. It blocks access to system RAM and device-exclusive MMIO regions.

## Important APIs/Data Structures
The only API is `int devmem_is_allowed(unsigned long pfn)`, where `pfn` is a physical page frame number. It uses `PFN_PHYS(pfn)` for physical-address conversion.

## Control Flow
The function first rejects pages covered by `iomem_is_exclusive()`. It then allows access only when `page_is_ram(pfn)` is false, and rejects RAM pages.

## Dependencies
It depends on memory-management, ioport, and IO helpers through `<linux/mm.h>`, `<linux/ioport.h>`, and `<linux/io.h>`.

## Integration Points
Generic `/dev/mem` implementations can call this function when an architecture does not provide a stronger override. It is part of the access-control path for physical memory reads and writes.

## Risks
The policy intentionally makes `/dev/mem` restrictive. Incorrect `page_is_ram()` or `iomem_is_exclusive()` behavior in an architecture can either overexpose memory or block legitimate device access. The function operates at PFN granularity, so callers must convert ranges carefully.

## Test/Build Signals
Signals include builds on architectures using the generic helper and runtime checks that RAM PFNs are denied, nonexclusive device PFNs are allowed, and exclusive IO memory is denied.

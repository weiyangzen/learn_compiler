# Research: sources/linux/arch/x86/mm/physaddr.h

## Purpose
This header provides a tiny helper to validate whether a physical address fits within the boot CPU’s supported physical-address width.

## Important APIs/data structures
- `phys_addr_valid(resource_size_t addr)` returns true for all addresses on 32-bit `phys_addr_t`, and on 64-bit `phys_addr_t` checks that no bits exceed `boot_cpu_data.x86_phys_bits`.

## Control flow
- The helper is inline and purely arithmetic.
- `CONFIG_PHYS_ADDR_T_64BIT` selects whether width checking is necessary.

## Dependencies
- Depends on `boot_cpu_data` from `<asm/processor.h>`.

## Integration points
- `physaddr.c` uses this helper in its 64-bit direct-map validation path.
- Any x86 MM code including the header can cheaply validate PFN-derived physical addresses against CPU width.

## Risks
- It validates address width only, not RAM presence or mapping legitimacy.
- Because it keys off boot CPU capabilities, heterogeneous or misreported hardware would be problematic, though x86 generally assumes uniformity here.

## Test/build signals
- Build signal is successful inline use from callers such as `physaddr.c`.
- There are no direct runtime logs or tests.

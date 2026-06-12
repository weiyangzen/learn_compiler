# Research: sources/linux/arch/x86/kernel/resource.c

## Purpose
- Trims candidate x86 resource allocations so they do not collide with reserved BIOS windows or, optionally, E820-described regions.

## Important APIs/Data Structures
- `resource_clip()`: shrinks a resource to avoid a conflicting range, keeping the larger surviving side.
- `remove_e820_regions()`: iterates the E820 table and clips a candidate resource against each entry when `pci_use_e820` is enabled.
- `arch_remove_reservations()`: architecture hook that applies BIOS and E820 clipping to memory resources.

## Control Flow
- `arch_remove_reservations()` applies a fixed BIOS ROM exclusion to memory resources, then optionally calls `remove_e820_regions()`.
- `remove_e820_regions()` walks E820 entries, clips the candidate resource when ranges overlap, and logs both the avoided region and any remaining allocatable fragment.

## Dependencies
- Depends on the global E820 table and `pci_use_e820` policy from x86 PCI resource allocation.

## Integration Points
- Used by x86 resource allocation paths that need to avoid handing firmware-reserved memory to PCI or other allocators.

## Risks
- The clipping heuristic keeps only the larger side of an overlap, which is simple but can discard a usable fragment.
- Behavior depends on E820 correctness; bad firmware tables can overconstrain or underconstrain allocator choices.

## Test/Build Signals
- Runtime logs from `resource: avoiding allocation from e820 entry ...` indicate the path is active.
- The file is small and primarily validated by correct downstream resource allocation behavior.


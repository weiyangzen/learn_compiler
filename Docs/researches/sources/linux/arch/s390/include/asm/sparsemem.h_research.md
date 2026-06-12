# Research: sources/linux/arch/s390/include/asm/sparsemem.h

## Purpose

Supplies s390 sparsemem geometry and node-selection hooks for generic memory-hotplug and section management.

## Important APIs/Data Structures

- Key macros/constants: `_ASM_S390_SPARSEMEM_H`, `SECTION_SIZE_BITS`, `MAX_PHYSMEM_BITS`, `memory_add_physaddr_to_nid`, `phys_to_target_node`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It has no direct includes and therefore relies mainly on prior inclusion context or generic compiler-provided types/macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. The source itself is 24 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.

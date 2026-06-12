# Research: sources/linux/arch/um/include/shared/mem_user.h

## Purpose
- Defines the shared UML host/kernel contract for `mem_user.h`, so both sides of the architecture can agree on ABI, helpers, or address-space conventions.

## Important APIs/Data Structures
- Primary callable surface includes `setup_physmem`, `map_memory`.
- Important constants/macros include `_MEM_USER_H`, `ROUND_4M`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.

## Dependencies
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

# Research: sources/linux/arch/um/include/shared/as-layout.h

## Purpose
- Defines the shared UML address-space contract, including stub region geometry and the exported globals that describe the guest/host memory layout.

## Important APIs/Data Structures
- Primary callable surface includes `linux_main`, `uml_finishsetup`, `void`.
- Important constants/macros include `STUB_START`, `STUB_CODE`, `STUB_DATA`, `STUB_DATA_PAGES`, `STUB_SIZE`, `STUB_END`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `generated/asm-offsets.h`, `sysdep/ptrace.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `generated/asm-offsets.h`, `sysdep/ptrace.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

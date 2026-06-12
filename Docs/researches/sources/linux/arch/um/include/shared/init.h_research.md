# Research: sources/linux/arch/um/include/shared/init.h

## Purpose
- Defines UML-specific init, setup, help, postsetup, and exitcall section annotations used by both kernel-side and host-side UML code.

## Important APIs/Data Structures
- Key types include declared structs `uml_param`.
- Primary callable surface includes `int`, `void`.
- Important constants/macros include `_LINUX_UML_INIT_H`.
- Lifecycle or registration hooks appear via `__uml_postsetup(fn)`, `__uml_setup(str, fn, help...)`, `__uml_setup(str, fn, help...)`, `__initcall(fn)`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `linux/compiler_types.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/compiler_types.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Because this is a shared UML header, dependency choices matter on both sides of the split architecture: host-side support code and kernel-side UML code must both be able to consume the contract.

## Integration Points
- It participates in architecture lifecycle registration through `__uml_postsetup(fn)`, `__uml_setup(str, fn, help...)`, `__uml_setup(str, fn, help...)`, `__initcall(fn)`.
- The file is part of the ABI boundary between UML kernel code and the host-side support process, so both compile domains integrate through the same definitions.

## Risks
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- Registration/build signals include `__uml_postsetup(fn)`, `__uml_setup(str, fn, help...)`, `__uml_setup(str, fn, help...)`, `__initcall(fn)`, which shows how the file enters UML boot or module setup.
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.

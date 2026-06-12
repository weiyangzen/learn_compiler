# Research: sources/linux/arch/openrisc/include/uapi/asm/Kbuild

## Purpose
Lists the OpenRISC user-visible headers that Kbuild exports during `headers_install`.

## Important APIs/Data Structures
- The file is mostly metadata or declarations rather than a dense implementation unit.

## Control Flow
This file contributes to the build graph rather than runtime execution; its main control flow is the order in which Kbuild or Kconfig evaluates the declarations.

## Dependencies
- Dependencies are the Linux generic subsystem headers included here and the architecture support code that provides the referenced helpers.

## Integration Points
- Participates in the architecture build or header-export pipeline rather than a runtime call chain.

## Risks
This file contributes to a userspace-visible ABI, so renumbering constants or reshaping structures would break ptrace, signal, ELF, or syscall expectations outside the kernel.

## Test/Build Signals
The practical signal is whether Kbuild selects the intended objects and generated artifacts for a given configuration and the resulting link succeeds. Header export and userspace compile coverage matter because these declarations leave the kernel tree via `headers_install`.

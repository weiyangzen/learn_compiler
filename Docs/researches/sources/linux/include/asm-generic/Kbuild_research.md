# Research: sources/linux/include/asm-generic/Kbuild

## Purpose
Lists mandatory asm-generic headers that architecture ports must provide or inherit through generated include plumbing.

## Important APIs/Data Structures
The file uses Kbuild variables, especially `mandatory-y`, to enumerate required headers such as `atomic.h`, `archrandom.h`, `barrier.h`, `bitops.h`, `io.h`, `irq.h`, `pci.h`, `rwonce.h`, `uaccess.h`, and many others.

## Control Flow
Kbuild consumes this list during header generation/export checks. There is no C runtime flow.

## Dependencies
Depends on the kernel Kbuild system and architecture include rules that decide whether each mandatory header is architecture-specific or falls back to asm-generic.

## Integration Points
Guides architecture bring-up by defining the baseline asm header surface expected by generic kernel code.

## Risks
Removing or misclassifying a mandatory header can break architecture builds far from the edited file. The list covers contracts, not implementations, so each named header must exist through some include path.

## Test/Build Signals
Architecture `make headers_check`, allmodconfig, and cross-builds are the primary signals. Missing headers surface as include failures during generic kernel compilation.

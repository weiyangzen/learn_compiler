# Research: sources/linux/arch/riscv/Kconfig.debug

## Purpose
This file is a narrow include point that pulls RISC-V kernel test/debug options into the architecture’s configuration tree.

## Important APIs/data structures
Its only content is `source "arch/riscv/kernel/tests/Kconfig.debug"`. The file itself defines no symbols.

## Control flow
At Kconfig parse time it simply delegates to the subordinate debug Kconfig file, making those options appear under the RISC-V architecture context.

## Dependencies
It depends on the existence and correctness of `arch/riscv/kernel/tests/Kconfig.debug` plus the generic Kconfig `source` mechanism.

## Integration points
This is the hand-off point between top-level architecture configuration and the RISC-V self-test/debug submenu. Other files, especially the main arch Kconfig, can include this file without duplicating the path to the test definitions.

## Risks
The file is simple, but its simplicity means the path is all that matters. If the sourced file moves or is renamed, debug configuration disappears entirely with no local fallback.

## Test/build signals
The main signal is that the expected RISC-V debug/test options appear in configuration UIs. Parser errors or missing-menu regressions would show up immediately during `menuconfig` or `oldconfig`.

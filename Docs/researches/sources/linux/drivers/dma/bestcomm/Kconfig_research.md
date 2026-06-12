# Research: sources/linux/drivers/dma/bestcomm/Kconfig

## Purpose
This file defines Kconfig options for the Freescale MPC52xx BestComm DMA subsystem and its task-specific helper modules.

## Important APIs/data structures
- `config PPC_BESTCOMM`: top-level tristate enabling the BestComm engine support.
- `config PPC_BESTCOMM_ATA`, `config PPC_BESTCOMM_FEC`, `config PPC_BESTCOMM_GEN_BD`: task-family-specific tristates layered on top of the core engine.
- `select PPC_LIB_RHEAP`: build-time dependency for the SRAM allocator used by BestComm.

## Control flow
- Kconfig presents `PPC_BESTCOMM` only when `PPC_MPC52xx` is enabled.
- Enabling the core option automatically selects `PPC_LIB_RHEAP`, which the SRAM allocator relies on.
- The subordinate ATA/FEC/GenBD options become available only if the core option is enabled, allowing task microcode/helper objects to be built separately from the engine.

## Dependencies
- Architecture dependency on `PPC_MPC52xx`.
- Allocator dependency on `PPC_LIB_RHEAP`.
- Build linkage to the BestComm makefile objects selected by these symbols.

## Integration points
- Controls whether `bestcomm-core.o`, `bestcomm-ata.o`, `bestcomm-fec.o`, and `bestcomm-gen-bd.o` are linked by the adjacent Makefile.
- Encodes the split between the reusable engine/SRAM core and task-specific protocol helpers.

## Risks
- The task modules depend on the core option but do not declare additional hardware-specific checks, so mismatched configuration can still produce unused modules.
- Because the task options are bare tristates with minimal help, configuration tooling or users may enable task helpers without understanding which peripheral drivers actually require them.

## Test/build signals
- Presence of `depends on PPC_MPC52xx` is the key build gate.
- `select PPC_LIB_RHEAP` is the strongest signal that the BestComm stack requires SRAM region heap management.
- Separate tristates for ATA/FEC/GenBD indicate modular build coverage for each BestComm task family.

# Research: sources/linux/arch/mips/lantiq/falcon/prom.c

## Purpose
- Performs Falcon-specific SoC identification and programs the boot ROM exception-vector handoff for NMI and EJTAG handlers.

## Important APIs/Data Structures
- `ltq_soc_detect(struct ltq_soc_info *i)` fills the shared SoC descriptor with part number, revision, subtype, compatible string, and human-readable name.
- `ltq_soc_nmi_setup()` and `ltq_soc_ejtag_setup()` install handler pointers into Falcon boot-vector registers.

## Control Flow
- `ltq_soc_detect()` reads `FALCON_CHIPID`, `FALCON_CHIPCONF`, and `FALCON_CHIPTYPE`, formats the revision string, and maps the chip subtype to Falcon-D, Falcon-V, Falcon-M, or generic Falcon naming.
- Once the descriptor is populated, it assigns `board_nmi_handler_setup` and `board_ejtag_handler_setup` so later boot code can patch the corresponding exception vectors.

## Dependencies
- Depends on Falcon register definitions from `lantiq_soc.h`, the shared `ltq_soc_info` contract in `../prom.h`, and generic MIPS trap symbols for the handler entry points.

## Integration Points
- Feeds the common Lantiq PROM layer with Falcon-specific identification data.
- Hooks board-level trap setup into the generic MIPS exception initialization sequence.

## Risks
- Unknown part numbers fall into `unreachable()`, so a new revision without code updates will fail hard rather than degrade gracefully.
- Programming wrong boot-vector addresses would break debug and NMI recovery paths that are usually only needed during failure.

## Test/Build Signals
- Visible runtime signals are the final `SoC:` string printed by the common PROM layer and correct availability of Falcon trap/debug paths.
- There are no file-local tests beyond successful early boot on real hardware.

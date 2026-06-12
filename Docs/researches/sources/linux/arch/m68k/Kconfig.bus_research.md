# Research: sources/linux/arch/m68k/Kconfig.bus

## Purpose
Declares bus-support options for m68k MMU systems, covering DIO, NuBus, Zorro, Amiga PCMCIA, ISA, and Atari ROM-port ISA.

## Important APIs/Data Structures
Key symbols are `DIO`, `NUBUS`, `ZORRO`, `AMIGA_PCMCIA`, `ISA`, and `ATARI_ROM_ISA`. It also sources `drivers/zorro/Kconfig`.

## Control Flow
When `MMU` is enabled, this fragment exposes bus choices constrained by machine type. Those symbols later control directory inclusion, driver visibility, and platform device registration paths.

## Dependencies
Depends on machine symbols such as `AMIGA`, `ATARI`, `HP300`, `MAC`, and `Q40`.

## Integration Points
Directly affects files in this subset: `amiga/pcmcia.c` is built behind `AMIGA_PCMCIA`, `amiga/platform.c` uses Zorro presence, and Atari EtherNEC support depends on `ATARI_ROM_ISA`.

## Risks
Bus options often unlock large driver menus, so mis-declared dependencies can expose unsupported hardware combinations. Hidden defaults like `ISA` on `AMIGA_PCMCIA`/`Q40` need to stay consistent with platform expectations.

## Test/Build Signals
Signals are menu visibility and correct object selection for PCMCIA/Zorro/ROM-port dependent code. Platform boot plus probe of the corresponding buses is the runtime validation.

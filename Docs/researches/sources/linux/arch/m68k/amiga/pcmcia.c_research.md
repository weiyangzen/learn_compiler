# Research: sources/linux/arch/m68k/amiga/pcmcia.c

## Purpose
Provides low-level Amiga Gayle PCMCIA slot control: reset, tuple reads, voltage/speed configuration, and write gating.

## Important APIs/Data Structures
Exports `pcmcia_reset()`, `pcmcia_copy_tuple()`, `pcmcia_program_voltage()`, `pcmcia_access_speed()`, `pcmcia_write_enable()`, and `pcmcia_write_disable()`. Maintains one cached `cfg_byte`.

## Control Flow
Reset asserts and releases Gayle reset with a short delay. Tuple copying walks attribute memory two bytes at a time until it finds the requested tuple ID or reaches the end marker. Voltage and speed helpers update the cached config byte and write it to the controller. Write-enable helpers toggle cardstatus bits.

## Dependencies
Depends on Gayle register definitions and PCMCIA constants from Amiga asm headers, plus timer/jiffies helpers for reset delay.

## Integration Points
Built only under `CONFIG_AMIGA_PCMCIA`. It underpins higher-level PCMCIA support on A1200/A600 systems and is also relevant to interrupt suppression in `amiints.c`.

## Risks
Tuple scanning comments note that attribute access may trigger a write-related interrupt. The hardware access model is very direct, so wrong delays or config bits can mis-power or mis-time cards.

## Test/Build Signals
Only built when PCMCIA support is enabled. Runtime signals are successful card reset, tuple discovery, and correct voltage/speed behavior on supported Amigas.

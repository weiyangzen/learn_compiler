# Research: sources/linux/drivers/mtd/maps/sc520cdp.c

## Purpose
This file is the AMD Elan SC520 Customer Development Platform flash map driver. It handles two 8 MiB 32-bit flash banks plus a 512 KiB 8-bit DIL flash device, optionally reprogramming SC520 PAR registers so Linux sees sane physical windows instead of BIOS-oriented aliases.

## Important APIs/Data Structures
`sc520cdp_map[]` is the three-entry `map_info` table. `mymtd[]` stores the probed device per bank, and `merged_mtd` stores the concatenated two-bank flash device. Under `REPROGRAM_PAR`, `struct sc520_par_table` describes the PAR target device, new register value, and fallback BIOS address.

## Control Flow
`init_sc520cdp()` first calls `sc520cdp_setup_par()` when PAR reprogramming is enabled. It then ioremaps each bank, initializes the simple map, and probes in order with `cfi_probe`, `jedec_probe`, and `map_rom`. If at least two devices are found, banks 0 and 1 are concatenated and registered. If all three are found, the DIL flash is registered separately. `cleanup_sc520cdp()` unregisters the merged and DIL devices, destroys per-bank maps, and unmaps all windows.

## Dependencies
The driver uses SC520 MMCR/PAR register layout, generic `ioremap()` accessors, MTD map probing, and `mtd_concat_create()` for the main flash banks.

## Integration Points
It is a legacy module init/exit driver. It registers whole devices only; there is no partition parser or static partition table in this file.

## Risks
PAR reprogramming changes memory decode behavior from BIOS defaults and can make assumptions about firmware layout invalid. Cleanup only unregisters the DIL device when all three devices were found and registered, matching the init logic but requiring care if that logic changes. Concatenation assumes the first two banks are compatible.

## Test/Build Signals
Build needs MTD map and concat support. Runtime signals include per-bank probe printk messages, creation of the concatenated device, optional DIL registration, and lack of ioremap/probe failures.

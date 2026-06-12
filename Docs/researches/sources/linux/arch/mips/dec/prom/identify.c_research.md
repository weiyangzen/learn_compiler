# Research: sources/linux/arch/mips/dec/prom/identify.c

## Purpose
- Identifies the DEC machine model from PROM firmware data and initializes essential machine-specific base addresses before the rest of platform setup runs.

## Important APIs and Data Structures
- `get_system_type()` builds a cached `"Digital ..."` string from `mips_machtype`.
- Inline helpers `prom_init_kn01()`, `prom_init_kn230()`, `prom_init_kn02()`, `prom_init_kn02xa()`, and `prom_init_kn03()` set `dec_kn_slot_base`, `dec_kn_slot_size`, `dec_tc_bus`, `ioasic_base`, and `dec_rtc_base`.
- `prom_identify_arch(u32 magic)` is the main identification routine.

## Control Flow
- The code fetches the system ID from either `prom_getenv("systype")` or `rex_getsysid()`, extracts type fields, then switches on the decoded machine class.
- Each recognized machine type sets `mips_machtype` and performs the corresponding early base-address initialization.
- For DS5000/2x0-class systems it distinguishes 3max+ from DS5900 using an IOASIC status bit.

## Dependencies
- Depends on PROM callback vectors, DEC register definitions, and globals exported by `dec/setup.c`.

## Integration Points
- Called from `prom/init.c` before interrupt, RTC, and bus setup.
- Exports `dec_rtc_base` and populates global machine identity used throughout the DEC subtree.

## Risks
- Incorrect system-ID decoding leads directly to wrong slot bases, RTC addresses, and interrupt setup tables.
- The DS5900 distinction uses live hardware register state, so bad IOASIC access this early would derail detection.

## Test/Build Signals
- Signals include correct `"This is a ..."` boot print and proper downstream behavior of RTC, IOASIC, and TURBOchannel setup.

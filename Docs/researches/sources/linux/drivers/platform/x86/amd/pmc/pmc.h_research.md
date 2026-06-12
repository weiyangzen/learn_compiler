# Research: sources/linux/drivers/platform/x86/amd/pmc/pmc.h

## Purpose
`pmc.h` is the private header for the AMD PMC driver. It centralizes SMU/PMC register offsets, message IDs, CPU IDs, shared driver structures, and helper prototypes used by the core, quirk, MP1 STB, and MP2 STB files.

## Important APIs/Data Structures
Important structures are `struct amd_pmc_dev`, `struct amd_mp2_dev`, `struct stb_arg`, `struct amd_pmc_bit_map`, and packed `struct smu_metrics`. The header declares `amd_pmc_send_cmd()`, `amd_stb_s2d_init()`, `amd_stb_read()`, `amd_stb_write()`, `amd_mp2_stb_init()`, `amd_mp2_stb_deinit()`, and quirk helpers.

## Control Flow
The core driver fills `amd_pmc_dev` during probe, then subordinate files use the shared device state to send SMU messages, write STB postcodes, register debugfs files, and apply quirks.

## Dependencies
It depends on Linux mutex/types support and constants from kernel bit macros via included users. Runtime code depends on AMD SMN, PCI root-device IDs, and SMU firmware message definitions encoded here.

## Integration Points
This header is the contract among `pmc.c`, `pmc-quirks.c`, `mp1_stb.c`, and `mp2_stb.c`. It also defines CPU IDs shared with probe gating and feature selection.

## Risks
Register and message constants are firmware contracts; incorrect values can break suspend/resume or debug trace collection. `struct amd_pmc_dev` is broad shared state, so changes can affect multiple subordinate files.

## Test/Build Signals
Build all PMC variants to ensure every prototype and structure member is consistent. Runtime signals include successful SMU command transport, S2Idle callbacks, debugfs registration, and optional MP2 STB initialization.

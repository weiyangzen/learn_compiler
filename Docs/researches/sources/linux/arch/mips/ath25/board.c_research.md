# Research: sources/linux/arch/mips/ath25/board.c

## Purpose
This file is the common ath25 platform entry layer. It provides flash-based board/radio configuration discovery, delegates memory/time/IRQ setup to the appropriate SoC backend, and installs ath25-wide halt and interrupt-dispatch hooks.

## Important APIs/Data Structures
- `ath25_find_config()` searches mapped flash for board and radio configuration blocks and copies them into RAM-backed `ath25_board`.
- `plat_mem_setup()`, `plat_time_init()`, `arch_init_irq()`, and `plat_irq_dispatch()` are the key architecture hooks.
- Internal heuristics include `find_board_config()`, `find_radio_config()`, `check_board_data()`, and radio-magic checks.
- `ath25_irq_dispatch` is a function pointer populated by SoC-specific code.

## Control Flow
At boot, `plat_mem_setup()` installs a minimal halt function, delegates to either `ar5312_plat_mem_setup()` or `ar2315_plat_mem_setup()`, and disables data watchpoints. `arch_init_irq()` initializes CPU IRQ support, then asks the active SoC backend to build its external IRQ domain and dispatch path. `plat_time_init()` similarly delegates timer setup. Separately, drivers or SoC init code call `ath25_find_config()`, which maps the flash aperture, searches backward for valid board data, optionally repairs broken board-data cases by generating MAC addresses, searches forward for matching radio config, copies both into RAM, and updates the shared `ath25_board` structure.

## Dependencies
- SoC backends declared in `ar5312.h` and `ar2315.h`.
- Shared device state from `devices.h` and `ath25_platform.h`.
- Linux flash mapping, ether-address helpers, MIPS IRQ helpers, and mem-mapped I/O APIs.

## Integration Points
This file is the coordinator between generic MIPS architecture hooks, ath25 shared board-data state, and the two SoC-family backends. Most other ath25 code relies on the `ath25_board` data populated here.

## Risks
- Board/radio discovery is heuristic and tolerant of known-broken layouts, which improves compatibility but increases the chance of false positives.
- The repair path can generate random MAC addresses, so systems with broken flash data may boot but lose stable identity.
- Flash is explicitly copied into RAM because direct access is unsafe early; bypassing that rule elsewhere would be dangerous.

## Test/Build Signals
- Boot logs about missing or found board/radio config are key runtime signals.
- Correct machine bring-up requires the chosen SoC backend to match the detected CPU and for `ath25_find_config()` to locate usable calibration/configuration data.

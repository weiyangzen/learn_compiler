# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/table.h

## Purpose
`table.h` declares the RTL8192DE hardware configuration arrays and their expected lengths. It is the contract between static table data in `table.c` and the PHY initialization logic in `phy.c`.

## Important APIs and Data Structures
The important declarations are the array length macros for PHY, PG, radio A/B, internal-PA radio A/B, MAC, and AGC tables, plus matching `extern u32` array declarations. There are no functions or structs.

## Control Flow
The header defines no executable behavior. It controls iteration bounds used by `phy.c` when walking register/value pairs or PG triples.

## Dependencies
The header assumes `u32` is visible to the including source. Its declarations must match the actual arrays in `table.c` and the stepping logic in `phy.c`.

## Integration Points
`table.c` includes this file for definitions. `phy.c` includes it to select the correct table and loop length during MAC, BB, RF, PG, and AGC programming.

## Risks
Length mismatches are the core risk. If a macro is too small, part of the hardware configuration is skipped; if too large, the consumer reads beyond the array. PG length must stay a multiple of three, while the other table lengths must stay compatible with pair iteration.

## Test and Build Signals
Successful compilation verifies symbol names and array sizes at declaration level. Runtime signals are successful table loading and absence of initialization failures caused by invalid register sequences.

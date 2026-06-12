# Research: sources/linux/drivers/memory/stm32-fmc2-ebi.c

## Purpose
This file implements the STM32 FMC2 External Bus Interface platform driver. It parses child-node timing and mode properties, programs SRAM/PSRAM/NOR chip-select registers, handles STM32MP1 versus STM32MP25 register differences, manages runtime PM, and populates child devices under the EBI bus.

## Important APIs and Data Structures
`struct stm32_fmc2_ebi` stores device state: clock, syscon regmap, SoC data, assigned banks, MP25 semaphore state, access-granted flag, and saved register values for suspend/resume. `struct stm32_fmc2_ebi_data` selects per-SoC property tables, enable register/bit, optional NWAIT conflict check, save/restore hooks, RIF access checks, and semaphore hooks. `struct stm32_fmc2_prop` describes one DT property: name, boolean/mandatory status, register type, mask/default, validation, unit conversion, and setter callback.

The two property tables are `stm32_fmc2_child_props[]` for MP1-style registers and `stm32_fmc2_mp25_child_props[]` for MP25-style registers. Setter helpers program transaction type, bus width, chip-select pulse count, address/data timing, clock period, latency, and boolean control bits.

## Control Flow
Probe allocates state, gets the match data, resolves the parent node regmap, obtains the clock and optional reset, enables runtime PM, resets the controller if possible, checks MP25 RIF access when needed, parses DT child banks, saves the programmed setup, and leaves the controller active for populated children.

DT parsing iterates available child nodes. Each child must have a unique `reg` value below `FMC2_MAX_BANKS`. MP25 can check access for each resource. EBI chip-select banks are disabled, configured by walking the per-SoC property table, then enabled. NAND bank assignment is tracked for the MP1 NWAIT conflict check. After all children are configured, the controller is enabled and child platform devices are populated.

Property parsing is table driven. Mandatory properties produce errors when missing. Optional missing numeric properties use reset defaults. Timing properties can be converted from nanoseconds to HCLK cycles or clock periods before being written. Check callbacks skip incompatible properties for the selected transaction mode instead of failing.

Suspend disables the controller, releases MP25 semaphores, runtime-suspends the device, and selects sleep pinctrl. Resume restores pinctrl, runtime-resumes, reacquires semaphores, replays saved register setup, and enables the controller.

## Dependencies
The driver depends on regmap, platform/OF child population, clock, reset, pinctrl PM, runtime PM, bitfield helpers, and syscon-backed FMC2 register access. MP25-specific paths use RIF isolation status, CID configuration, and hardware semaphores through FMC2 registers.

## Integration Points
OF compatibles are `st,stm32mp1-fmc2-ebi` and `st,stm32mp25-fmc2-ebi`, selecting separate `stm32_fmc2_ebi_data`. Child nodes use `st,fmc2-ebi-cs-*` properties for transaction type, bus width, wait behavior, timing, and chip-select behavior. The driver populates child devices after programming banks, so NOR/SRAM/PSRAM child drivers depend on successful EBI setup.

## Risks
The property parser silently skips properties when a mode check fails, which can hide misconfigured DT properties. Register programming is order-dependent: transaction type is documented as the first property because later checks depend on BCR/BTR mode bits. MP25 access denial can leave the driver in a read-only/coherency mode depending on isolation state. The shared NWAIT signal cannot be used by both EBI and NAND, and this is enforced only after parsing all children.

## Test and Build Signals
Build signals include successful compilation of the platform driver and both match-data tables. Runtime tests should cover MP1 and MP25 compatibles, no-child failure, duplicate/invalid bank rejection, required transaction-type rejection, timing conversion at different clock rates, suspend/resume register replay, child population, and MP25 denied-access paths. Logs such as "setup chip select X failed" and "FMC2 is not ready to be used" identify DT or access failures.

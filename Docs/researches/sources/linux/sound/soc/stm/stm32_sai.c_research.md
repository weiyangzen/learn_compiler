# Research: sources/linux/sound/soc/stm/stm32_sai.c

## Purpose
`stm32_sai.c` implements the STM32 SAI parent platform driver. It owns parent-level resources such as global registers, bus clock, reset, IRQ number, synchronization routing, hardware capability discovery, and child subdevice population.

## Important APIs/Data Structures
- Compatible-specific `struct stm32_sai_conf` instances describe STM32F4, STM32H7/MP1, and STM32MP25 behavior.
- `struct stm32_sai_data` comes from `stm32_sai.h` and stores parent MMIO, clocks, IRQ, saved global-control register, configuration, and a `set_sync` callback.
- Key helpers are `stm32_sai_pclk_enable()`, `stm32_sai_pclk_disable()`, `stm32_sai_sync_conf_client()`, `stm32_sai_sync_conf_provider()`, `stm32_sai_set_sync()`, and `stm32_sai_get_parent_clk()`.

## Control Flow
Probe allocates parent state, maps the global register region, copies compatible configuration, gets the bus clock for non-F4 parts, optionally gets `x8k` and `x11k` parent clocks, obtains the IRQ, resets the controller, enables `pclk` to read hardware configuration/version registers, updates FIFO size and SPDIF/PDM capability when registers identify the IP, disables `pclk`, stores the sync callback, and populates child platform devices. Sync setup can be called by child SAI subblocks: the client writes its sync input selection and the provider writes global sync output after checking no conflicting provider is already configured.

## Dependencies
The file depends on common clock, reset, OF platform population, pinctrl PM, DMAengine PCM headers, and the shared `stm32_sai.h` definitions. It binds `st,stm32f4-sai`, `st,stm32h7-sai`, and `st,stm32mp25-sai`.

## Integration Points
SAI subblock drivers populated from child nodes use the parent data for IRQ, configuration, clock parents, and synchronization routing. Machine drivers normally bind to the child DAIs rather than the parent device directly.

## Risks
The parent enables `pclk` unconditionally for hardware register access; F4 configuration must ensure `pclk` is valid or the helper behavior is compatible. Synchronization provider selection rejects conflicting providers but does not clear an existing provider during runtime reconfiguration. System suspend saves only the parent global-control register and relies on child drivers for subblock context. Probe capability discovery depends on hardware ID register values.

## Test/Build Signals
Build with `CONFIG_SND_SOC_STM32_SAI`, which also builds the subblock driver. Runtime signals include parent probe, child population, correct hardware capability logs, sync provider/client setup across SAI subblocks, reset deassertion, and suspend/resume restoring the global control register and pinctrl states.

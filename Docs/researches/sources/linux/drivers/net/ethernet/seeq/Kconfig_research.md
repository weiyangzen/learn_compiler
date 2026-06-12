# Research: sources/linux/drivers/net/ethernet/seeq/Kconfig

## Purpose
- Defines Kconfig visibility and build options for SEEQ Ethernet drivers.
- Groups Acorn/ANT Ether3 and SGI Seeq8003 support under the `NET_VENDOR_SEEQ` vendor menu.

## Important APIs/Data Structures
- `config NET_VENDOR_SEEQ` is a boolean vendor gate, defaults to enabled, and depends on `HAS_IOMEM`.
- `config ARM_ETHER3` is a tristate option for Acorn/ANT Ether3 support and depends on `ARM && ARCH_ACORN`.
- `config SGISEEQ` is a tristate option for SGI Seeq Ethernet controller support and depends on `SGI_HAS_SEEQ`.

## Control Flow
- If `NET_VENDOR_SEEQ` is disabled, the Ether3 and SGISEEQ driver prompts are skipped.
- If enabled and dependencies are satisfied, the user can choose built-in, module, or disabled state for each driver.
- The selected symbols are consumed by the SEEQ Makefile to include `ether3.o` and/or `sgiseeq.o`.

## Dependencies
- Depends on global networking Kconfig context that sources this vendor Kconfig.
- Uses architecture feature symbols to restrict drivers to the hardware platforms they support.
- Pairs directly with `sources/linux/drivers/net/ethernet/seeq/Makefile`.

## Integration Points
- `CONFIG_ARM_ETHER3` controls compilation of the Acorn expansion-card Ether3 driver.
- `CONFIG_SGISEEQ` controls compilation of the SGI platform Seeq8003 driver.
- `NET_VENDOR_SEEQ` is a menu/visibility gate only; disabling it does not by itself compile code.

## Risks
- `NET_VENDOR_SEEQ` defaults to `y`, so the vendor menu is visible on all `HAS_IOMEM` configurations even though child drivers are architecture-limited.
- Architecture dependencies must remain accurate; relaxing them could expose drivers that include architecture-specific headers.
- Help text is brief and does not distinguish SEEQ chip variants beyond platform names.

## Test/Build Signals
- Kconfig checks should show `ARM_ETHER3` only on Acorn ARM configurations and `SGISEEQ` only when `SGI_HAS_SEEQ` is present.
- Build signals are `CONFIG_ARM_ETHER3` producing `ether3.o` and `CONFIG_SGISEEQ` producing `sgiseeq.o`.

# Research: sources/linux/drivers/firmware/broadcom/bcm47xx_sprom.c

## Purpose
This file converts Broadcom NVRAM variables into `struct ssb_sprom` and bcma board information. It supplies early fallback SPROM providers for ssb and bcma buses on BCM47xx-style systems where SoC devices do not have directly readable SPROM hardware.

## Important APIs/Data Structures
- `bcm47xx_fill_sprom()` is the main exported-style filler for a `struct ssb_sprom`, optional key prefix, and fallback behavior.
- `bcm47xx_sprom_register_fallbacks()` registers ssb and/or bcma fallback callbacks and is run at `fs_initcall()`.
- `bcm47xx_get_sprom_ssb()` and `bcm47xx_get_sprom_bcma()` are conditional bus fallback callbacks.
- `create_key()` and `get_nvram_var()` build prefixed/postfixed NVRAM keys and optionally fall back to unprefixed names.
- `nvram_read_u8/s8/u16/u32()` are macro-generated parsers for numeric NVRAM values.
- Specialized readers handle split board flags, LED duty cycle, MAC address parsing, and alpha-2 country code fields.
- `mac_addr_used` tracks generated offsets for replacement wireless MAC addresses.

## Control Flow
The fill process starts by reading Ethernet addresses and PHY data, board flags, and `sromrev`. It then handles custom fields such as country code and LED duty cycle, adds per-core path data for SPROM revisions 4/5/8/9, and finally calls `bcm47xx_sprom_fill_auto()` to process a large revision-mask table of NVRAM-to-SPROM mappings. Each automatic entry checks whether `BIT(sprom->revision)` is allowed before parsing and assigning the field.

For ssb fallback, SoC buses use no prefix, while PCI buses build a `pci/<bus>/<slot>/` prefix. For bcma fallback, PCI hosts build a PCI prefix and may rewrite it through `bcm47xx_sprom_apply_prefix_alias()` when `devpathN` variables point to a shorter alias such as `0:`. SoC bcma hosts try to derive an `sb/<core_index>/` prefix from the 802.11 core and enable fallback to unprefixed names. bcma board vendor/type fields are also filled.

MAC handling compensates for Broadcom default wireless addresses beginning with `00:90:4c` by deriving replacement addresses from `et0macaddr` and incrementing the last half of the address while preserving the OUI portion.

## Dependencies
The file depends on the NVRAM API from `bcm47xx_nvram.c`, ssb/bcma bus APIs, Ethernet/MAC helpers, hex parsing support, and conditional compile-time availability of `CONFIG_SSB`, `CONFIG_SSB_SPROM`, `CONFIG_BCMA`, and `CONFIG_BCM47XX`.

## Integration Points
The integration surface is fallback registration through `ssb_arch_register_fallback_sprom()` and `bcma_arch_register_fallback_sprom()`. Wireless and bus drivers consume the resulting `struct ssb_sprom` and `struct bcma_boardinfo`. The file is tightly coupled to NVRAM variable naming conventions used by Broadcom CFE and board data.

## Risks
The automatic mapping table is broad and revision-sensitive; mistakes in bitmasks can silently omit or populate wrong SPROM fields. Prefix handling is subtle because PCI, SoC, and alias forms can all refer to the same logical device. The MAC replacement logic uses a static `mac_addr_used`, so repeated calls influence later generated addresses. Many parse failures are warnings with unchanged defaults rather than hard errors, which can make bad NVRAM difficult to detect. Some revision support is explicitly incomplete with TODO notes for rev 11.

## Test/Build Signals
Build is controlled by `CONFIG_BCM47XX_SPROM` and its dependency on `CONFIG_BCM47XX_NVRAM`. Runtime signals include successful fallback registration at fs init, correct SPROM population for ssb SoC, ssb PCI, bcma PCI, and bcma SoC cases, proper prefix aliasing from `devpathN`, and valid MAC generation when default Broadcom placeholder addresses are present. Regression testing should use multiple SPROM revisions because many fields are gated by revision masks.

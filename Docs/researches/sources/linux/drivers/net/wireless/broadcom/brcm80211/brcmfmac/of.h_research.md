# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/of.h

## Purpose

`of.h` declares the brcmfmac device-tree probe helper and provides a no-op fallback when Open Firmware support is disabled.

## Important APIs/Data Structures

- `brcmf_of_probe(struct device *dev, enum brcmf_bus_type bus_type, struct brcmf_mp_device *settings)` is declared for `CONFIG_OF` builds.
- The non-`CONFIG_OF` inline version returns `0`, leaving platform settings unchanged.
- The function signature ties together the Linux device, brcmfmac bus type, and mutable module/platform settings.

## Control Flow

The only control flow is conditional compilation. With OF support, callers link to `of.c`. Without OF support, callers continue probe with a successful no-op result.

## Dependencies

The declaration depends on `struct device`, `enum brcmf_bus_type`, and `struct brcmf_mp_device` being visible to includers. The active implementation requires `CONFIG_OF`; the header itself intentionally keeps fallback behavior small.

## Integration Points

Bus probe and common setup code can call `brcmf_of_probe` unconditionally. This avoids scattering `CONFIG_OF` conditionals through bus-specific code while still allowing device-tree data to populate board, clock, country, MAC, and SDIO settings when available.

## Risks

In non-OF builds, missing device-tree parsing is silent by design. Any caller that assumes device-tree settings were applied must check configuration or resulting settings explicitly. Signature changes must be synchronized with `of.c` and all probe callers.

## Test/Build Signals

Compile both `CONFIG_OF=y` and `CONFIG_OF=n` variants. Runtime tests with OF enabled should observe populated platform settings; with OF disabled, probe should continue without dereferencing OF-only symbols.

# Research: sources/linux/drivers/firmware/efi/sysfb_efi.c

## Purpose
Applies EFI system framebuffer quirks before generic sysfb registration. It corrects broken firmware framebuffer base, stride, width, height, and portrait/landscape reports for known systems.

## Important APIs/data structures
`efifb_dmi_list` stores Apple-specific fallback modes. DMI tables drive `efifb_set_system()`, `efifb_swap_width_height()`, and `efifb_check_and_swap_width_height()`. `efifb_fwnode_ops` adds a device link to a PCI host bridge when DT PCI ranges overlap the EFI framebuffer.

## Control flow
`sysfb_apply_efi_quirks()` runs DMI matchers unless firmware explicitly asks to skip quirks, then applies width/height swaps for EFI framebuffers. `sysfb_set_efifb_fwnode()` attaches a firmware node so `add_links` can express PCI dependency ordering.

## Dependencies
Uses DMI, EFI, screen_info, sysfb, PCI resources, OF PCI range parsing, platform devices, and VGA video type constants.

## Integration points
Called by generic system framebuffer setup. Its output feeds simplefb, efifb, or DRM handoff decisions through `screen_info`.

## Risks
Incorrect DMI matches can corrupt framebuffer geometry. PCI BAR validation is conditional on `CONFIG_PCI`; systems without PCI checking trust static data more. Device-link logic depends on accurate DT PCI ranges.

## Test/build signals
Compiled with EFI sysfb support. Runtime validation is visual framebuffer bring-up plus dmesg messages showing DMI-detected framebuffer parameters.

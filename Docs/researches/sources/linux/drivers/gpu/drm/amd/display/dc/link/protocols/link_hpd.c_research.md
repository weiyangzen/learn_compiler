# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.c

## Purpose
Implements basic hot-plug-detect helpers for AMD DC links: HPD state read, enable/disable, debounce/filter programming, GPIO acquisition, and HPD source-line mapping.

## Important APIs/Data Structures
- `link_get_hpd_state()`, `link_enable_hpd()`, and `link_disable_hpd()` delegate to link encoder functions.
- `link_enable_hpd_filter()` toggles cached filter state and programs or clears hardware filtering.
- `program_hpd_filter()` chooses debounce delays by connector signal type.
- `link_get_hpd_gpio()` resolves BIOS HPD information into a GPIO IRQ object.
- `get_hpd_line()` maps GPIO IRQ source to `enum hpd_source_id`.

## Control Flow
Simple wrapper functions check `link->link_enc` before calling encoder methods. Filter programming chooses HDMI/DVI delays of 500 ms connect and 100 ms disconnect, DP delays of 80 ms connect and 0 ms disconnect, and skips LVDS/eDP/default signals. HPD line discovery obtains BIOS HPD info, creates a GPIO IRQ object for supported DCE/DCN versions, maps IRQ source to HPD source ID, then destroys the GPIO object.

## Dependencies
- Includes `link_hpd.h` and `gpio_service_interface.h`.
- Uses BIOS callbacks, GPIO service helpers, encoder function tables, and DC IRQ source constants.

## Integration Points
- Used by detection and hotplug infrastructure that needs generic link-level HPD handling.
- Encapsulates encoder-vs-GPIO differences for HPD line lookup.
- `program_hpd_filter()` is called when enabling filters and can also be used by setup paths.

## Risks
- Missing `link_enc` causes most operations to silently do nothing or return false.
- HPD filter delays are hard-coded policy values and can affect MST/SST switching or passive dongle behavior.
- `get_hpd_line()` only uses the GPIO path for `dce_version <= DCN_VERSION_4_01`; newer paths return unknown unless another mechanism is used elsewhere.

## Test/Build Signals
- No tests are present.
- Build coverage verifies BIOS, GPIO, and encoder API compatibility.
- Runtime signals are HPD IRQ mapping, debounce behavior, and detection stability across connector types.

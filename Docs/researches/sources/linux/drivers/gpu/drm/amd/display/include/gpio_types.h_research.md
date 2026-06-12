# Research: sources/linux/drivers/gpu/drm/amd/display/include/gpio_types.h

## Purpose
Defines shared GPIO identifiers, result codes, modes, pin metadata, and configuration payloads for the AMD display GPIO subsystem.

## Important APIs/data structures
Key enums include `gpio_result`, `gpio_id`, GPIO sub-enumerations for generic/HPD/pads/VIP/sync/GSL, `gpio_ddc_line`, `gpio_mode`, `gpio_signal_source`, and config type enums. Structures include `gpio_pin_info`, `gpio_ddc_config`, `gpio_hpd_config`, `gpio_generic_mux_config`, `gpio_gsl_mux_config`, and the tagged union `gpio_config_data`.

## Control flow
This file has no executable control flow. It defines data contracts used by the interface and service layers to identify pins, choose modes, and pass specialized config data.

## Dependencies
Relies on `uint32_t` and `bool` being available from surrounding includes. It intentionally avoids broader inter-component includes in places such as `gpio_gsl_mux_config`.

## Integration points
Consumed by `gpio_interface.h`, `gpio_service_interface.h`, HPD/DDC code, generic mux setup, and sync/GSL routing. Enum ranges are used as vector indices, so contiguous values are part of the ABI.

## Risks
Changing enum ordering or min/max constants can break array indexing and hardware mapping. Some max constants, such as generic max limited to B, may not include all declared enum values. Config union interpretation depends entirely on the `type` tag.

## Test/build signals
Builds fail when dependent GPIO implementations disagree with enum names or struct layout. Runtime validation should check every supported GPIO ID/enum maps to expected offsets, masks, output polarity, and DDC/HPD behavior.

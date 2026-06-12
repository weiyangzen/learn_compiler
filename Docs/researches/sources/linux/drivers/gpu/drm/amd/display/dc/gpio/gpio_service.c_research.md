# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/gpio_service.c

## Purpose
Implements the GPIO service that owns version-specific translator/factory instances, pin busyness tracking, IRQ creation, DDC creation, and mux configuration.

## Important APIs/Data Structures
Key APIs include `dal_gpio_service_create`, `dal_gpio_service_destroy`, `dal_gpio_service_create_irq`, `dal_gpio_service_create_generic_mux`, `dal_gpio_service_open`, `dal_gpio_service_close`, `dal_gpio_create_ddc`, `dal_ddc_open`, and IRQ source helpers. Main data is `struct gpio_service` with `translate`, `factory`, `ctx`, and per-ID `busyness` arrays.

## Control Flow
Service creation initializes translator and factory for the DCE/DCN version, then allocates busyness arrays from factory pin counts. GPIO open checks busyness, chooses the factory getter/descriptor callback by ID, opens the hardware pin, and marks it busy. DDC creation translates an offset to a line enum, creates paired data/clock GPIOs, and `dal_ddc_open` opens/configures both pins.

## Dependencies
Uses GPIO public/service interfaces, `hw_translate.h`, `hw_factory.h`, `gpio_service.h`, and `hw_gpio.h`.

## Integration Points
This is the integration hub between version dispatch, public GPIO objects, DDC handles, HPD IRQ helpers, and generic mux setup.

## Risks
Busyness arrays are allocated from factory counts, so any translator returning an enum outside the advertised count can index invalid memory. Sync/GSL open support is incomplete despite some translators mapping those IDs.

## Test/Build Signals
Runtime tests should create/destroy services per supported version, open/close DDC and HPD pins, verify busy rejection, and exercise DDC open rollback paths.

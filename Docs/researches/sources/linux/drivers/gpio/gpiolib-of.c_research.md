# Research: sources/linux/drivers/gpio/gpiolib-of.c

## Purpose
This file implements the Open Firmware/devicetree GPIO backend. It counts and resolves GPIO phandles, converts OF GPIO flags to gpiolib lookup flags, applies legacy binding quirks, registers devicetree GPIO chip translation helpers, handles GPIO hog dynamic reconfiguration, and maps GPIO ranges to pinctrl.

## Important APIs/Data Structures
The local `enum of_gpio_flags` represents OF-specific flag bits before conversion to generic lookup flags. Public functions include `of_gpio_count()`, `of_find_gpio()`, `of_gpiochip_get_lflags()`, `of_gpiochip_add()`, `of_gpiochip_remove()`, and `of_gpiochip_instance_match()`. For dynamic OF, `gpio_of_notifier` points at `of_gpio_notify()`.

Important helper groups include property counting, `of_get_named_gpiod_flags()`, legacy rename quirks, polarity fixups, two-cell and three-cell `of_xlate` functions, and pin-range registration.

## Control Flow
Consumer lookup enters `of_find_gpio()`. It iterates standard GPIO property names such as `<con_id>-gpios` and `<con_id>-gpio`, calls `of_get_named_gpiod_flags()` to parse phandles and find a matching GPIO device by `of_xlate`, then applies quirk-based polarity and binding adjustments. If standard names fail, it tries explicit legacy quirk lookup functions. Finally it converts OF flags to generic lookup flags.

Chip setup enters `of_gpiochip_add()`, which selects a default two-cell or three-cell translator if the driver did not provide one, validates cell count, registers pinctrl ranges from `gpio-ranges`, and marks GPIO hog child nodes populated. Removal clears hog population flags and releases the node reference. Dynamic OF notifications add or remove hogs when complete hog nodes appear or disappear.

## Dependencies
This file depends on OF core parsing, GPIO device/chip internals, GPIO machine lookup flags, pinctrl range APIs, and many conditional subsystem symbols used to preserve old binding behavior. It also depends on the GPIO chip's `of_xlate` callback or default xlate helpers.

## Integration Points
It is the devicetree implementation behind firmware-node GPIO lookup and count operations. GPIO provider registration calls `of_gpiochip_add()`/`remove()`. Pinctrl integration uses `gpio-ranges`, while dynamic overlays integrate through `gpio_of_notifier`.

## Risks
Legacy quirk handling is broad and subsystem-dependent; a polarity fix for one binding can surprise another if matching is too loose. Three-cell multi-instance chips require a correct `of_node_instance_match()` implementation. Dynamic hog add/remove supports whole hog nodes but not arbitrary in-place modifications. The source snapshot contains duplicated/malformed fragments around SPI chip-select quirk handling and dynamic helper declaration, which would be build-risk signals if compiled as-is.

## Test/Build Signals
Build coverage should include `CONFIG_OF_GPIO`, `CONFIG_OF_DYNAMIC`, `CONFIG_PINCTRL`, and representative subsystem quirk configurations. Runtime tests should verify standard phandle lookup, legacy property fallback, active-low and open-drain conversion, SPI chip-select polarity, GPIO hog add/remove, multi-instance three-cell translation, and `gpio-ranges` pinctrl mapping.

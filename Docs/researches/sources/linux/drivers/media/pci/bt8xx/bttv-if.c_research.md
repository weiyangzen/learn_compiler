# Research: sources/linux/drivers/media/pci/bt8xx/bttv-if.c

## Purpose
Provides the legacy exported GPIO interface for external kernel modules that still address bttv cards by numeric card index.

## Important APIs/Data Structures
Exports `bttv_get_pcidev()`, `bttv_gpio_enable()`, `bttv_read_gpio()`, and `bttv_write_gpio()`. These functions operate through global `bttvs[]` and `bttv_num`, then delegate to the `gpio_*` macros from `bttvp.h`.

## Control Flow
Each function validates the card index against `bttv_num`, checks that the `struct bttv` pointer exists, then performs the requested operation. Reads also reject devices marked `shutdown`. Enable writes update `BT848_GPIO_OUT_EN`; masked writes update `BT848_GPIO_DATA`; optional debug tracking logs the resulting GPIO state.

## Dependencies
Depends on `bttvp.h` for the global device table, GPIO macros, and debug flags. The underlying register operations are implemented in `bttv-gpio.c` and require a live bttv device with mapped MMIO.

## Integration Points
Used by older out-of-tree or companion kernel modules, such as historical IR/GPIO users. Newer code is expected to use the `bttv-sub` bus and `bttv_gpio_*()` helpers instead.

## Risks
The API is global-index based and lacks object lifetime protection beyond range/null/shutdown checks. `bttv_write_gpio()` does not check `shutdown`, unlike reads. Callers can race hotplug removal or conflict with card audio/input GPIO ownership.

## Test/Build Signals
Build requires symbol export support and the bttv private header. Runtime smoke tests are successful symbol resolution by dependent modules, expected `-EINVAL`/`-ENODEV` on invalid or removed cards, and GPIO state changes visible through bttv debug tracking.

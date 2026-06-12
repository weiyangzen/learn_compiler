# Research: sources/linux/drivers/pinctrl/renesas/pinctrl-rza1.c

## Purpose

`pinctrl-rza1.c` implements a combined pin controller and GPIO driver for Renesas RZ/A1 family SoCs, including RZ/A1H, RZ/A1M, and RZ/A1L variants. Unlike the SuperH `pfc-sh*.c` table files, this file contains an active platform driver: it maps controller registers, registers a pinctrl device, parses Device Tree pinmux nodes into dynamic groups/functions, registers GPIO chips from child nodes, and programs per-port mux and GPIO registers.

The driver supports 12 ports with 16 pins per port and uses a packed Device Tree `pinmux` value where bits `[15:0]` contain the pin ID and bits `[31:16]` contain the alternate function number.

## Important APIs and Data Structures

- Register offset macros define RZ/A1 port register blocks: `RZA1_P_REG`, `PPR`, `PM`, `PMC`, `PFC`, `PFCE`, `PFCEA`, `PIBC`, `PBDC`, and `PIPC`. `RZA1_ADDR()` computes a per-port address.
- `RZA1_NPORTS`, `RZA1_PINS_PER_PORT`, `RZA1_NPINS`, `RZA1_PIN_ID_TO_PORT()`, and `RZA1_PIN_ID_TO_PIN()` define pin numbering.
- `MUX_PIN_ID_MASK`, `MUX_FUNC_MASK`, and `MUX_FUNC()` decode packed DT pinmux cells.
- `MUX_FLAGS_BIDIR`, `MUX_FLAGS_SWIO_INPUT`, and `MUX_FLAGS_SWIO_OUTPUT` describe special mux behavior for bidirectional pins and software-controlled I/O pins.
- `struct rza1_bidir_pin`, `rza1_bidir_entry`, `rza1_swio_pin`, `rza1_swio_entry`, and `rza1_pinmux_conf` hold SoC-specific exception tables. Separate `rza1h_pmx_conf` and `rza1l_pmx_conf` instances are selected by compatible string.
- `struct rza1_mux_conf` is the parsed per-pin mux descriptor stored as function data in the generic pinmux core.
- `struct rza1_port` stores a per-port spinlock, port ID, base address, and pin descriptor pointer.
- `struct rza1_pinctrl` stores driver state: device, mutex for generic pinctrl/pinmux registrations, mapped base, ports, pins, pinctrl descriptor/device, and match data.
- `rza1_gpiochip_template`, `rza1_pinctrl_ops`, and `rza1_pinmux_ops` connect the implementation to gpiolib, pinctrl, and pinmux core APIs.

## Control Flow

`rza1_pinctrl_init()` registers the platform driver at `core_initcall` time. `rza1_pinctrl_probe()` allocates state, maps the MMIO resource with `devm_platform_ioremap_resource()`, initializes the mutex, stores OF match data, fills `pinctrl_desc`, and calls `rza1_pinctrl_register()`.

`rza1_pinctrl_register()` allocates 192 pin descriptors and 12 `rza1_port` records, names pins as `P<port>-<pin>`, initializes per-port locks, registers and enables the pinctrl device, then calls `rza1_gpio_register()`.

`rza1_gpio_register()` counts GPIO-chip child nodes, allocates GPIO chip and range arrays, and calls `rza1_parse_gpiochip()` for each child. GPIO parsing reads the `gpio-ranges` property, derives the port from the pinctrl base, fills a gpiochip from `rza1_gpiochip_template`, registers it with `devm_gpiochip_add_data()`, and adds a pinctrl GPIO range.

Device Tree pinmux parsing is handled by `rza1_dt_node_to_map()`. It counts pins either in the node's own `pinmux` property or across child nodes, allocates mux/group/function data, calls `rza1_parse_pinmux_node()`, dynamically registers one group and one function with identical names, and returns a single `PIN_MAP_TYPE_MUX_GROUP` map.

`rza1_set_mux()` retrieves the selected generic group and function, then applies each stored `rza1_mux_conf` with `rza1_pin_mux_single()`. That routine resets the pin, merges DT-specified SWIO flags with SoC exception-table flags, programs bidirectional control if needed, writes `PFC/PFCE/PFCEA` bits for alternate mode `(mux_func - 1)`, chooses PIPC or software-I/O direction handling, and finally enables peripheral mode with `PMC`.

GPIO request/free/direction/get/set operations reset pins to port mode, toggle `PM`, `PIBC`, `PBDC`, `PMC`, and `PIPC`, and access `P`/`PPR` data bits under the per-port spinlock.

## Dependencies

- Linux APIs: platform driver, OF matching/parsing, fwnode GPIO child iteration, devm allocation, MMIO mapping, spinlocks, mutexes, gpiolib, pinctrl, pinmux, pinconf generic parsing, and scoped OF child iteration.
- Local pinctrl internals: `../core.h`, `../devicetree.h`, `../pinconf.h`, and `../pinmux.h` provide generic group/function helpers and map allocation helpers.
- Device Tree bindings must provide compatible strings `renesas,r7s72100-ports` or `renesas,r7s72102-ports`, a memory resource, pinmux properties, and optional GPIO child nodes with `gpio-ranges`.

## Integration Points

The driver integrates with OF through `rza1_pinctrl_of_match[]`. `renesas,r7s72100-ports` selects the RZ/A1H/RZ/A1M exception table, while `renesas,r7s72102-ports` selects the RZ/A1L table.

Pinctrl consumers reference DT nodes whose names become both function and group names. Each node or child node supplies packed `pinmux` cells; optional generic pinconf properties such as input enable or output enable influence SWIO direction for special pins.

GPIO integration is child-node based. Each GPIO chip maps to one port through its `gpio-ranges` entry and is linked back to pinctrl with `pinctrl_add_gpio_range()`.

Hardware integration is per-port MMIO. The driver programs function selection via `PFC`, `PFCE`, and `PFCEA`, peripheral mode via `PMC`, GPIO direction via `PM`, input buffers via `PIBC`, bidirectional control via `PBDC`, and peripheral I/O control via `PIPC`.

## Risks

- Device Tree parsing is strict. Missing `pinmux` properties in mixed parent/child layouts, invalid packed pin IDs, or inconsistent `gpio-ranges` values cause probe or map creation failures.
- Alternate functions are numbered 1 to 8 in DT but 0 to 7 in registers. `rza1_pin_mux_single()` subtracts one, so invalid zero function values would underflow the selector logic.
- SWIO direction handling is subtle. DT-provided input/output flags override only part of the SoC exception-table behavior, and bidirectional flags are merged separately.
- The driver dynamically registers groups/functions while pinctrl maps are requested; the mutex protects generic helpers, but duplicate node names or repeated map creation could stress generic registration assumptions.
- Per-port spinlocks protect register read-modify-write sequences, but there is no higher-level transaction across all registers needed for a mux change. Intermediate states are intentionally used during reset and mux programming.
- Errors in the static RZ/A1H/RZ/A1L bidirectional and SWIO exception tables would only appear for affected peripheral pins.

## Test and Build Signals

- Build coverage should include `pinctrl-rza1.c` with pinctrl, gpiolib, OF, and pinconf generic support enabled.
- Probe-time signals include successful MMIO mapping, pinctrl registration, pinctrl enablement, and optional logs for registered GPIO controllers.
- Device Tree validation should cover both compatible strings, parent-level and child-level `pinmux` properties, generic input/output pinconf flags, and valid/invalid `gpio-ranges`.
- Runtime tests should verify GPIO request/free, input/output direction, value read/write, and conversion between GPIO mode and peripheral mode.
- Peripheral tests should exercise regular mux pins, bidirectional pins, and SWIO exception pins on both RZ/A1H/M and RZ/A1L data tables.

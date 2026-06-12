# Research: sources/linux/drivers/gpio/gpio-spacemit-k1.c

## Purpose
`gpio-spacemit-k1.c` implements SpacemiT K1/K3 GPIO support. It exposes four 32-line banks from one controller, handles bank-specific register offsets for K1 and K3 layouts, and provides threaded nested edge interrupts.

## Important APIs/data structures
`struct spacemit_gpio_data` holds a register-offset table and four bank offsets. `struct spacemit_gpio` stores the device, selected data, and four `spacemit_gpio_bank` objects. Each bank embeds `gpio_generic_chip`, stores its base, IRQ mask, rising-edge mask, and falling-edge mask. The immutable `spacemit_gpio_chip` provides IRQ ack, mask, unmask, set_type, and print_chip callbacks.

## Control flow
Probe gets match data, maps the shared MMIO resource, gets one parent IRQ, enables `core` and `bus` clocks, and adds four banks. Each bank initializes a generic GPIO chip with level, set, clear, and direction registers, configures request/free/generic config, sets OF three-cell support and instance matching, installs the gpio IRQ chip, disables and clears interrupt hardware, requests the shared threaded parent IRQ, registers the gpiochip, and marks the IRQ domain as wired. The threaded IRQ handler reads and clears GEDR, filters by the bank IRQ mask, and calls `handle_nested_irq()` for each pending mapped line.

## Dependencies
The driver depends on platform MMIO, OF match data, two clocks, generic GPIO helpers, gpiolib IRQ support, threaded shared IRQs, and register-layout data for K1/K3.

## Integration points
OF compatibles are `spacemit,k1-gpio` and `spacemit,k3-gpio`. All four banks share one parent IRQ but register separate gpiochips and domains. `of_node_instance_match` lets OF resolve the correct bank instance, and `of_gpio_n_cells = 3` supports three-cell GPIO specifiers.

## Risks
K1 and K3 register offsets and bank offsets differ; wrong match data causes all register access to hit the wrong addresses. The IRQ set_type function accepts any type bits but only programs rising and falling edge masks, so level types effectively disable edge detection without returning an error. Each bank requests the same shared IRQ with separate dev_id state; pending filtering must be correct to avoid spurious handling. There is no explicit locking around cached IRQ masks.

## Test/build signals
Build coverage should include clocks, generic GPIO, and threaded IRQ support. Runtime tests should cover both K1 and K3 compatibles, four-bank registration, GPIO get/set/direction per bank, OF bank instance matching, shared IRQ dispatch to the correct bank, rising/falling/both-edge masks, IRQ masking/unmasking, and clock acquisition failure paths.

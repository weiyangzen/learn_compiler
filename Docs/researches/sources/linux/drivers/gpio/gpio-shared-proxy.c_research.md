# Research: sources/linux/drivers/gpio/gpio-shared-proxy.c

## Purpose
`gpio-shared-proxy.c` exposes a single shared GPIO descriptor as a proxy gpiochip. It lets multiple users vote for an effective output-high state while protecting direction and configuration changes on the underlying shared line.

## Important APIs/data structures
`struct gpio_shared_proxy_data` stores the one-line gpiochip, the shared descriptor, device pointer, and whether this proxy currently voted high. The underlying shared state is `struct gpio_shared_desc` from `gpiolib-shared.h`, including the real `gpio_desc`, use count, high vote count, saved config, sleepability, and lock. The driver is an auxiliary-bus driver matching `gpiolib_shared.proxy`.

## Control flow
Probe obtains the shared descriptor with `devm_gpiod_shared_get()`, allocates proxy state, fills a one-line gpiochip, chooses sleeping or non-sleeping get/set callbacks based on the underlying descriptor, and registers the chip. Request/free increment and decrement the shared use count under the shared lock. Direction output is unrestricted for a single user, but with multiple users it refuses to switch an input line to output and otherwise applies vote-counted output state. Setting high increments the shared high count on the first local high vote and drives hardware high only when transitioning from zero high votes; setting low removes the local vote and drives hardware low only when the last high vote disappears.

## Dependencies
The file depends on the auxiliary bus, gpiolib consumer and provider APIs, `gpiolib-shared.h`, cleanup guards, and lockdep assertions for shared-descriptor locking.

## Integration points
It is not a normal platform GPIO hardware driver. It is instantiated by gpiolib shared infrastructure as an auxiliary device and proxies real descriptor operations including get, set, config, direction, and `to_irq()`.

## Risks
The semantics are cooperative: conflicting users can still request different configurations, and the driver only logs when configs differ after multiple users exist. Direction changes are restricted under multi-user conditions but depend on accurate `usecnt`. Vote accounting must remain consistent with request/free and direction-output initialization. The proxy has only one GPIO line, so consumers expecting a multi-line chip would be misconfigured.

## Test/build signals
Build coverage requires auxiliary bus and shared gpiolib support. Runtime tests should cover single-user direction/config behavior, multi-user refusal to change output/input direction incompatibly, high-vote reference counting, sleeping and non-sleeping descriptor paths, config conflict logging, and `to_irq()` forwarding.

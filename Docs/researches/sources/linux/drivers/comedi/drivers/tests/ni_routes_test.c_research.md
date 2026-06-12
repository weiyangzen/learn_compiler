# Research: sources/linux/drivers/comedi/drivers/tests/ni_routes_test.c

## Purpose
This file is a Comedi unit-test module for the NI routing helpers implemented elsewhere in the NI driver stack. It builds fake routing tables and also probes known board names so it can validate route assignment, route sorting, route lookup, register translation, trigger validation, and route enumeration behavior.

## Important APIs/data structures
- `struct ni_device_routes DR` is the local fake routing database used for most behavioral tests.
- `struct ni_board_struct board` and `struct ni_private private` emulate the minimal board/private state expected by the NI routing helpers.
- Macros such as `O()`, `B()`, `V()`, `RVI()`, `I1()/I2()/I3()`, and `O9()` compactly construct names, lookup indices, and expected register values.
- Test helpers `route_set_dests_in_order()` and `route_set_sources_in_order()` assert route sorting properties.
- The test body exercises NI routing APIs such as `ni_assign_device_routes()`, `ni_sort_device_routes()`, `ni_find_route_set()`, `ni_route_to_register()`, `ni_lookup_route_register()`, `ni_count_valid_routes()`, and `ni_get_reg_value()`.

## Control flow
The module init function `ni_routes_unittest()` builds a static array of test function pointers and passes it to `exec_unittests()`. Early tests initialize fake or real board identities with `init_pci_6070e()`, `init_pci_6220()`, or `init_pci_fake()`, then later tests reuse the prepared `private.routing_tables`. Most tests are straight assertions: they call one routing helper, compare against a fixed expected value, and rely on `unittest()` to accumulate pass/fail counts and log details.

## Dependencies
- Includes `../ni_stc.h` and `../ni_routes.h` for routing names, register constants, structures, and helper prototypes.
- Includes `unittest.h` for the tiny test harness and logging macros.
- Uses standard kernel module infrastructure from `<linux/module.h>`.

## Integration points
- Integrates with the NI Comedi routing implementation only through public driver-local headers and helper calls; it does not own routing logic itself.
- Registers as a loadable kernel module via `module_init()` / `module_exit()`.
- Uses board names like `"pci-6070e"` and `"pci-6220"` to verify that the route-assignment tables exported by the NI routing code are wired correctly.

## Risks
- The file hard-codes expected route counts, route ordering, and register values, so it will fail when upstream routing tables legitimately change and the tests are not updated in lockstep.
- The fake dataset deliberately includes indirect routes and missing register values; that is useful coverage, but it also means helpers that change indirect-route semantics can break many assertions at once.
- Coverage is focused on lookup/validation behavior. It does not simulate full hardware programming or concurrent driver usage.

## Test/build signals
- Positive signal: successful module load runs `exec_unittests("ni_routes", ...)` and prints a passed/failed summary to the kernel log.
- Build signal: the file is a normal kernel module test and depends on the NI routing headers compiling cleanly.
- Failure signal: every failed assertion logs `FAIL <function>:<line>` with context from `unittest()`.

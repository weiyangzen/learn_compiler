# Research: sources/linux/arch/powerpc/platforms/powermac/pfunc_core.c

## Purpose
This file is the core PowerMac platform-function engine. It parses Open Firmware `platform-do-*` properties into callable PMF objects, resolves target and actor nodes, dispatches PMF bytecode through handler tables, and manages lifetime plus IRQ-client registration for those functions.

## Important APIs and Data Structures
- Opcode definitions `PMF_CMD_*` and the parser dispatch table `pmf_parsers[]`.
- `struct pmf_cmd`: parser cursor state with bytecode bounds, current function, instance data, arguments, and parse error state.
- `struct pmf_device`: registered actor node plus handler table, function list, and reference count.
- Exported APIs: `pmf_register_driver`, `pmf_unregister_driver`, `pmf_find_function`, `pmf_call_function`, `pmf_call_one`, `pmf_do_functions`, `pmf_register_irq_client`, `pmf_unregister_irq_client`, and `pmf_do_irq`.
- Internal helpers for reference counting and lookup: `pmf_find_device`, `pmf_add_function_prop`, `pmf_add_functions`, `__pmf_find_function`.

## Control Flow
Driver registration calls `pmf_add_functions`, which scans `platform-do-*` properties on a node, allocates a `pmf_function` per encoded function, and performs an initial parse pass with `handlers == NULL` so `pmf_parse_one` can validate bytecode and shrink the function length to the consumed command stream. Runtime invocation finds matching functions by name, phandle, and flags, optionally creates per-call instance state through `handlers->begin`, re-parses and executes commands via handler callbacks, then tears down state with `handlers->end`. IRQ clients bind to PMF functions flagged as interrupt generators and use `pmf_do_irq` to broadcast callbacks.

## Dependencies
- OF node properties carry the PMF bytecode and function-routing metadata.
- Handler implementations live in backend files such as `pfunc_base.c` and `low_i2c.c`.
- Kernel list, refcount, module, mutex, and spinlock primitives protect PMF objects and IRQ-client lists.

## Integration Points
- `pfunc_base.c` registers GPIO/MMIO backends against PMF.
- `low_i2c.c` registers I2C-capable PMF backends and uses the same dispatcher.
- Any PowerMac subsystem that needs firmware-described sequencing can call `pmf_do_functions` or `pmf_call_function`.
- IRQ-capable PMF nodes tie device-tree-described interrupt events back into module callbacks through `pmf_register_irq_client`.

## Risks
- The file comments admit incomplete race handling and locking design; it relies on a mix of `pmf_lock`, `pmf_irq_mutex`, and module refs.
- Bytecode parsing trusts in-file command definitions and only bounds-checks against the property length; semantic mismatches are backend-specific.
- Two commands are explicitly unimplemented (`SHIFT_BYTES_RIGHT` and `SHIFT_BYTES_LEFT`), so firmware using them would fail.
- Because execution reparses bytecode every call, parser changes affect both validation and runtime semantics.

## Test/Build Signals
- The exported symbol set is large, so interface regressions are easy to detect at link time.
- Useful runtime signals are successful driver registration from `platform-do-*` properties, correct execution of `PMF_FLAGS_ON_INIT/ON_SLEEP/ON_WAKE/ON_DEMAND`, and working IRQ callback registration.
- Build/runtime coverage should include both simple MMIO/GPIO opcodes and the I2C-related opcode family.

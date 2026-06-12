# Research: sources/linux/drivers/comedi/drivers/ni_routing/tools/ni_names.py

## Purpose

This module derives the symbolic NI signal-name dictionaries used by the routing tools. It bridges from the generated `comedi_h` Python bindings to stable `name -> value` and `value -> name` maps for all routable NI signals.

## Important APIs/data structures

- `ni_macros` lists parameterized NI naming macros such as `NI_PFI`, `TRIGGER_LINE`, `NI_RTSI_BRD`, `NI_CtrSource`, and related counter signal families.
- `get_ni_names()` returns `(name_dict, val_dict)`.
- `name_to_value` and `value_to_name` are module-level dictionaries computed at import time.
- The function explicitly seeds non-`NI_` symbols `PXI_Star` and `PXI_Clk10`.

## Control flow

At import time, `get_ni_names()` runs. It first adds the fixed PXI symbols, then expands each macro family by calling the corresponding function from `comedi_h` over its valid index range, then adds non-callable `NI_*` constants that fall within the global NI naming window. Finally, it inverts the resulting map to build `value_to_name`.

## Dependencies

- `comedi_h`, the `ctypesgen`-produced Python binding of `linux/comedi.h`.
- The numeric constraints `NI_COUNTER_NAMES_MAX`, `NI_NAMES_BASE`, and `NI_NUM_NAMES` from that generated module.

## Integration points

- `convert_py_to_csv.py` uses `value_to_name` to label CSV headers and rows.
- `make_blank_csv.py` uses the same mapping to emit the template matrix.
- `convert_csv_to_c.py` depends on the exact string spellings matching callable names resolvable in `comedi_h`.

## Risks

- Import-time execution means any problem with `comedi_h` immediately breaks the whole tooling stack.
- The reverse map assumes signal values are unique; duplicate numeric values would collapse names.
- Macro-range discovery relies on `f(-1) - f(0)`, which works for the current NI macro families but is a convention-sensitive technique.

## Test/build signals

- Successful import and population of both dictionaries is the key signal.
- The presence of PXI names alongside `NI_*` names is a useful sanity check because they are added through a different path.
- Stable numeric ordering through `value_to_name.items()` is foundational for deterministic CSV generation and diff quality.

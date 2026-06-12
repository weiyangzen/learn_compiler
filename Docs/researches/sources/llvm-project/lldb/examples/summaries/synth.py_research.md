# Research: sources/llvm-project/lldb/examples/summaries/synth.py

## Purpose
This example implements a generic Python-object synthetic child provider for LLDB. It demonstrates how a provider can manufacture children from Python object state rather than only exposing native fields.

## Important APIs and Data Structures
`PythonObjectSyntheticChildProvider` stores the original value and a generated children list. It implements LLDB's synthetic-provider protocol: `make_children`, `num_children`, `get_child_index`, `update`, `has_children`, `gen_child`, and `get_child_at_index`.

## Control Flow
Construction stores the `SBValue` and builds children. `update` regenerates the child list. LLDB queries counts, child names, and child values by index; helper `gen_child` creates synthetic `SBValue` instances for display.

## Dependencies
The script imports `lldb` and depends on `SBValue` creation APIs such as creating values from data, expression, or address depending on the generated child.

## Integration Points
It is an examples/summaries provider meant to be registered as a type synthetic. It can be used as a template for custom formatters that expose dynamic or computed children.

## Risks
Synthetic children may not correspond to actual memory, so users can misinterpret them as real fields. Child creation must preserve valid type/data ownership or LLDB display can fail.

## Test/Build Signals
The primary checks are script import, provider registration, stable child count after `update`, and successful display of each synthetic child in an LLDB session.

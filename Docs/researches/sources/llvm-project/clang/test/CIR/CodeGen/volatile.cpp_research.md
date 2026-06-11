# Research: sources/llvm-project/clang/test/CIR/CodeGen/volatile.cpp

Source group: `group-005064-2ce078f64c9a`
Grouped report: `Docs/researches/groups/group-005064-2ce078f64c9a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/volatile.cpp`
Purpose: verifies that volatile semantics survive through CIR for loads, stores, field accesses, bitfields, and volatile-qualified member functions.

Important symbols/configuration: `test_load`, `test_store`, `Foo` with volatile fields and a volatile bitfield `z:4`, field load/store helpers, and `struct A` with volatile-qualified `set_x`/`get_x`. CIR checks focus on `cir.load volatile`, `cir.store volatile`, `cir.get_member`, `cir.get_bitfield ... {is_volatile}`, and `cir.set_bitfield ... {is_volatile}`.

Dependencies/integration role: ties CIR memory-effect qualifiers to LLVM volatile memory ops and bitfield extraction/update sequences. It is important for ABI-visible object access semantics and optimizer barriers.

Risks: bitfield lowering is the sharp edge here because volatility must apply to the underlying byte load/store, not just the high-level field access. Any refactor of member-address or bitfield helpers can silently drop `volatile` and would be caught here.

Study notes: `test_load_field1` and `test_load_field2` intentionally prove both propagation directions: volatile through the pointer type and volatile from the field declaration itself. The member functions show that a `volatile this` qualifier effectively forces volatile access to ordinary field `x`.

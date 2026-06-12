# Research: sources/llvm-project/libcxx/utils/gdb/libcxx/printers.py

## Purpose

This Python module defines GDB pretty-printers for common libc++ standard library types. It lets GDB display containers, strings, smart pointers, iterators, and stream positions in user-oriented forms instead of raw implementation fields.

The module is designed to work with libc++ objects compiled with either the stable ABI or unstable ABI. It registers loader hooks on GDB object-file events so pretty-printers are installed per program space when a debugged binary is loaded.

## Important APIs and Data Structures

Important helper functions include:

- `addr_as_long(addr)` converts a GDB address value to an unsigned integer.
- `_remove_cxx_namespace`, `_remove_generics`, `_remove_std_prefix`, and `_prettify_typename` normalize libc++ implementation type names for lookup and display.
- `_data_field` and `_size_field` handle historical libc++ field spelling differences.
- `_typename_for_nth_generic_argument` and `_typename_with_n_generic_arguments` format template arguments.

Printer classes implement GDB's Python pretty-printer protocol through `to_string()`, `children()`, `display_hint()`, and iterator methods. Covered types include `std::tuple`, `std::basic_string`, `std::string_view`, `std::unique_ptr`, `std::shared_ptr`/`weak_ptr`, `std::vector`, `std::bitset`, `std::deque`, `std::list`, `std::queue`, `std::stack`, `std::priority_queue`, ordered maps/sets, unordered maps/sets, their iterators, and `std::fpos`.

`RBTreeUtils`, `AbstractRBTreePrinter`, and `AbstractRBTreeIteratorPrinter` encapsulate ordered tree traversal and iterator formatting. `AbstractUnorderedCollectionPrinter` and `AbstractHashMapIteratorPrinter` encapsulate unordered collection traversal.

`LibcxxPrettyPrinter` is the top-level dispatcher. Its `lookup` dictionary maps normalized type names such as `vector`, `map`, and `__hash_iterator` to the matching printer class.

## Control Flow

GDB imports the module and calls `register_libcxx_printer_loader()`. That function connects `_register_libcxx_printers` to `gdb.events.new_objfile` and `_unregister_libcxx_printers` to `gdb.events.clear_objfiles`.

When a new object file arrives, `_register_libcxx_printers` checks the program space, records endianness in a module variable, and registers one `LibcxxPrettyPrinter` if it has not already been installed. When object files are cleared, `_unregister_libcxx_printers` removes the registered printer from the program space.

During printing, GDB calls the `LibcxxPrettyPrinter` instance with a `gdb.Value`. The dispatcher rejects non-struct types and known libstdc++ implementation namespaces, prettifies the type name, strips template arguments, maps the resulting standard type name to a printer class, and constructs that printer. GDB then calls the constructed printer's methods to display the summary and child entries.

Container printers usually cache all needed fields in `__init__`, because the file notes that GDB clients may call pretty-printer methods in an order that does not start with `to_string()`.

## Dependencies

The module depends on GDB's embedded Python API: `gdb`, `gdb.printing`, `gdb.lookup_type`, `gdb.Value`, type codes, event hooks, `default_visualizer`, and pretty-printer registration.

It depends on libc++ internal layout names such as `__rep_`, `__begin_`, `__end_`, `__cap_`, `__tree_`, `__table_`, `__node_`, `__ptr_`, and others. It also contains compatibility logic for older field names without trailing underscores.

The only non-GDB Python dependency is the standard `re` module.

## Integration Points

This file integrates with debugger startup or libc++ debug support scripts that import it and call `register_libcxx_printer_loader()`. It is not part of the libc++ runtime library; it is developer tooling.

Integration with GDB relies on the top-level printer name `libcxx_pretty_printer` and per-progspace registration to avoid repeated global registration. Each individual printer integrates through GDB's expected display hints: strings return `string`, sequential containers return `array`, and map-like containers return `map`.

The module also integrates indirectly with libc++ ABI stability. Field layout changes in libc++ containers require matching updates in these printers, otherwise debug display can become wrong or fail.

## Risks

The largest risk is tight coupling to private libc++ implementation fields. A container layout change, ABI macro change, or missing debug information can break one or more printers. `StdSharedPointerPrinter` already has a fallback when shared control block fields are missing because libc++ was built without debug info.

Some tree and iterator logic uses heuristics to avoid dereferencing invalid pointers. For example, `RBTreeUtils.parent()` checks pointer alignment and low addresses. These heuristics can misclassify corrupt data or unusual targets.

The `_libcpp_big_endian` assignment inside `_register_libcxx_printers` lacks an explicit `global`, so it does not update the module-level variable. In this file as shown, that variable is not otherwise used, but it is a maintenance hazard.

The script must run inside GDB. Ordinary Python test runners cannot import it unless the `gdb` module is stubbed.

## Test/Build Signals

Useful validation signals include:

- Importing the module inside GDB and calling `register_libcxx_printer_loader()` without exceptions.
- GDB smoke tests that print representative libc++ values for every mapped type.
- Coverage for both empty and non-empty containers, `vector<bool>`, short and long strings, null and non-null smart pointers, ordered/unordered iterators, and builds with limited libc++ debug info.
- Syntax checking is best done inside GDB's Python environment because plain `python3 -m py_compile` will fail if `gdb` is not importable.

# Research: sources/llvm-project/lldb/examples/synthetic/libcxx.py

## Purpose
This module implements LLDB summaries and synthetic children for libc++ standard-library types. It decodes libc++ private layouts for strings, vectors, lists, maps, deques, and shared pointers.

## Important APIs and Data Structures
Top-level helpers include `make_string`, `is_short_string`, `extract_short_size`, `stdstring_SummaryProvider`, `get_buffer_end`, and `get_buffer_endcap`. Provider classes include `stdvector_SynthProvider`, `stdlist_entry`, `stdlist_iterator`, `stdlist_SynthProvider`, `stdmap_iterator_node`, `stdmap_iterator`, `stdmap_SynthProvider`, `stddeque_SynthProvider`, and `stdsharedptr_SynthProvider`. `__lldb_init_module` registers formatter commands.

## Control Flow
String summaries decode short and long string layouts. Container providers read implementation fields during `update`, cache begin/end pointers or node roots, compute child counts, and create indexed children on demand. List and map iterators walk linked-list or tree structures with loop/cap guards. Deque logic translates a logical index into block and offset coordinates.

## Dependencies
The module imports `Enum`, `stderr`, `sys`, `lldb`, and `lldb.formatters.Logger`. It depends on LLDB `SBValue`/`SBType` APIs, libc++ ABI layout details, compressed-pair representations, target pointer size, and type category registration.

## Integration Points
`__lldb_init_module` integrates the providers into LLDB's `libcxx` category. The file complements `gnu_libstdcpp.py` by targeting libc++ rather than GNU libstdc++ layouts.

## Risks
Private libc++ layouts change across ABI versions and build modes. Compressed-pair and string short/long discrimination are common failure points. Incorrect count or block-size calculations can return invalid children or hide valid elements. Traversal over corrupted inferior memory must avoid unbounded loops.

## Test/Build Signals
Tests should load the module and inspect representative empty, single-element, and multi-element `std::string`, `std::vector`, `std::list`, `std::map`, `std::deque`, and smart pointer values built with libc++. Registration through `__lldb_init_module`, child count correctness, and no uncaught exceptions are key signals.

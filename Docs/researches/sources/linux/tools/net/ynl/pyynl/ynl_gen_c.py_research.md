# Research: sources/linux/tools/net/ynl/pyynl/ynl_gen_c.py

## Purpose

`ynl_gen_c.py` is the YNL YAML-to-C generator. It emits UAPI headers, kernel-side policy/table code, and user-space request/response stubs from one netlink family specification.

## Important APIs and Data Structures

Core model classes extend the YNL spec library: `Family`, `AttrSet`, `Operation`, `SubMessage`, `EnumSet`, `EnumEntry`, `Struct`, `Selector`, and many `Type*` subclasses. `RenderInfo` carries the current family, operation, mode, fixed header, and request/reply structs. `CodeWriter` owns indentation, output comparison, generated function prototypes, structs, and conditional blocks. Attribute type classes implement policy generation, C member layout, setters, netlink put/get code, and free paths.

## Control Flow

`main()` parses mode, header/source selection, spec path, output file, excluded operations, extra user headers, and function prefix. It loads and validates a `Family`, writes generation metadata, chooses headers, then dispatches by mode. UAPI mode renders enums and constants. Kernel header/source mode renders policies, op tables, multicast groups, and family structs. User header/source mode renders C types, free helpers, parsers, request builders, dump/do wrappers, notification wrappers, and family descriptors.

## Dependencies

The script imports `SpecFamily`, spec element classes, `SpecSubMessage`, PyYAML, regex, temp-file, file comparison, and path utilities. Generated C depends on YNL runtime headers, generated family headers, Linux UAPI headers, and kernel netlink headers depending on mode.

## Integration Points

Generated files contain `YNL-GEN` and optional `YNL-ARG` comments consumed by `ynl-regen.sh`. User tests and `ynltool` include generated `*-user.h` headers and link generated protocol objects.

## Risks

Generator bugs affect many families at once. Recursive nests, selector passing, global policies, sparse enum validation, binary lengths, presence bits, and notification type consistency are high-risk areas because they shape ABI-facing structs and memory ownership.

## Test and Build Signals

Useful signals are successful `--mode user|kernel|uapi --header|--source` generation, stable `--cmp-out` output, generated code compiling with `tests/Makefile` and `ynltool/Makefile`, and runtime success of the YNL C and CLI tests.

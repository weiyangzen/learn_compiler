# Research: sources/linux/tools/net/ynl/pyynl/lib/nlspec.py

## Purpose

`nlspec.py` parses YAML netlink specifications into Python objects. It models constants, attribute sets, structs, sub-messages, operations, multicast groups, and full families while resolving cross-references and optionally validating against a JSON schema.

## Important APIs and Data Structures

- `SpecException` reports spec parsing and validation failures.
- `SpecElement` is the common base with raw YAML access, family back-reference, identifier-safe names, and deferred `resolve()` support.
- `SpecEnumEntry` and `SpecEnumSet` model enum and flags definitions, including raw values, user values, masks, and documentation checks.
- `SpecAttr` and `SpecAttrSet` model netlink attributes, numeric ids, multi-attribute behavior, nested sets, structs, byte order, display hints, sub-messages, and subset inheritance.
- `SpecStructMember` and `SpecStruct` model fixed headers and binary struct layouts.
- `SpecSubMessage` and `SpecSubMessageFormat` model selector-driven polymorphic attribute payloads.
- `SpecOperation` models requests, replies, events, notifications, values, modes, fixed headers, and resolved attribute sets.
- `SpecMcastGroup` models multicast groups.
- `SpecFamily` is the root parser and lookup container for constants, attribute sets, messages, operations, notifications, values, multicast groups, protocol metadata, and kernel-family metadata.

## Control Flow

`SpecFamily.__init__()` opens the spec, verifies the SPDX tag, loads YAML, chooses protocol and operation id model, finds or loads the schema, validates with `jsonschema` if enabled, initializes lookup dictionaries, and runs a deferred-resolution loop. Each `SpecElement` adds itself to `_resolution_list`; the loop repeatedly calls `resolve()` until all dependencies are resolved or no progress is possible.

`SpecFamily.resolve()` first records definitions, then builds attribute sets, sub-message definitions, and operations. Unified operation models assign one increasing value per listed operation. Directional models independently track request and response ids, with special handling for do/dump replies and async events. Resolved operations populate request-value, response-value, operation, and notification lookup maps.

Subset attribute sets merge parent attribute definitions with overriding YAML fields. Operations resolve their attribute set directly, from a referenced notification target, or reject unresolved non-reserved operations.

## Dependencies

The parser depends on `collections`, `importlib`, `os`, and PyYAML. Schema validation dynamically imports `jsonschema` only when validation is requested. It reads schema paths relative to the spec path unless an explicit schema path is provided.

## Integration Points

`YnlFamily` subclasses `SpecFamily` in `ynl.py`, using the parsed model for encoding, decoding, policy lookup, and dynamic operation methods. `cli.py` uses `SpecFamily` directly for `--validate`. Code generators and documentation tools can subclass `new_*()` factory methods to create richer model types while preserving base resolution behavior.

## Risks

The deferred-resolution loop catches `KeyError` and `AttributeError`; real bugs that look like unresolved references can be delayed until the loop stalls. Directional id handling is subtle because request and response ids can be omitted, explicit, or absent for notifications. Subset attribute merging uses dictionary union, so child fields override parent fields wholesale. Specs without SPDX tags or with schema drift fail early.

## Test and Build Signals

Signals include `SpecFamily(spec, schema)` successfully loading representative specs, expected `ops`, `ntfs`, `msgs`, `req_by_value`, and `rsp_by_value` contents, enum masks matching flag values, subset attribute ids matching the parent set, schema validation failures producing `SpecException` or jsonschema errors, and directional/unified operation ids matching the YAML model.

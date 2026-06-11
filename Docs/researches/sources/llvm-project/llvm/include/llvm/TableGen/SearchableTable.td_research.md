# Research: sources/llvm-project/llvm/include/llvm/TableGen/SearchableTable.td

Source group: `group-006239-c3a2f5cdc8ff`
Grouped report: `Docs/researches/groups/group-006239-c3a2f5cdc8ff_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/SearchableTable.td`
- Purpose: declarative schema for generating searchable enums/tables from TableGen records.
- Important symbols:
  - `GenericEnum`: defines a generated C++ enum from all records deriving from `FilterClass`; optional `NameField`, `ValueField`, `UnderlyingType`.
  - `GenericTable`: defines a generated C++ array/table from records deriving from `FilterClass`; configurable `Fields`, optional `PrimaryKey`, `PrimaryKeyName`, `PrimaryKeyEarlyOut`, `PrimaryKeyReturnRange`, and optional record-level filter via `FilterClassField`.
  - `SearchIndex`: defines secondary lookup indices over a `GenericTable`, with `Key` and optional `EarlyOut`.
  - `SearchableTable`: legacy combined table/enum form.
- Dependencies/configuration: pure `.td` schema, no implementation here. It assumes a backend exists that interprets fields like `TypeOf_<Field>` to disambiguate emitted C++ types.
- Integration role: consumed by a TableGen backend to emit binary-search-friendly static data structures and lookup APIs, typically for target metadata tables.
- Risks:
  - `Fields` typing is partly inferred and partly string-driven (`TypeOf_xxx`), so schema mistakes become generator or emitted-C++ errors.
  - `EarlyOut` is only valid when the first key field is integral; the contract is documented but not enforced here.
  - `PrimaryKeyReturnRange` changes lookup ABI shape and must match consumer expectations.
- Study notes: this file is declarative only; the real behavior lives in the corresponding backend emitter. When reading generated code, map emitted enum/table/search functions back to these record fields.

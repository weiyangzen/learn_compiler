# Research: sources/linux/lib/build_OID_registry

## Purpose
`build_OID_registry` is a Perl build script that generates a static C registry for ASN.1 Object Identifiers listed in an input header.

## Important APIs and Data Structures
- Inputs: `<in-h-file>` containing `OID_<name>, /* dotted.oid */` entries.
- Output: `<out-c-file>` containing `oid_index`, `oid_data`, and `oid_search_table`.
- Internal arrays: `@names`, `@oids`, `@indices`, `@lengths`, encoded OID octets, hash values, and sorted index table.

## Control Flow
The script validates arguments, reads OID enum/comment pairs, computes DER-like base-128 encoded lengths, emits an index table, encodes all OIDs, computes byte hash values, sorts entries by hash/length/content, and writes the generated C tables.

## Dependencies
The script depends on Perl, `Cwd::abs_path`, the `srctree` environment variable, and the external `bc` command for decimal-to-binary conversion.

## Integration Points
The kernel build uses this script to generate the OID registry consumed by ASN.1 and certificate/key parsing code. The generated file records the script path relative to `srctree`.

## Risks
- The regex only accepts comments matching a narrow dotted-number form starting with 0, 1, or 2.
- Shelling out to `bc` for each component can fail if `bc` is unavailable or slow for large registries.
- Output ordering must match lookup expectations in the consumer code.
- `srctree` must be set for relative script-name emission.

## Test/Build Signals
- Build should regenerate the registry deterministically from a known header.
- Tests should compare encoded OID bytes for simple and multi-octet components, verify `OID__NR` index termination, and confirm search table ordering.

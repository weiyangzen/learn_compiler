# Research: sources/linux/security/apparmor/secid.c

## Purpose
`secid.c` maps AppArmor labels to numeric security identifiers and converts between secids, labels, and LSM security contexts. It provides the AppArmor side of generic kernel secctx/secid interfaces.

## Important APIs/Data Structures
- `aa_secids` is an IRQ-safe xarray that maps secid values to `struct aa_label *`.
- `AA_FIRST_SECID` reserves low secid values and starts dynamic allocation at 2.
- `aa_secid_to_label()`, `apparmor_secid_to_secctx()`, `apparmor_lsmprop_to_secctx()`, `apparmor_secctx_to_secid()`, and `apparmor_release_secctx()` implement conversion APIs.
- `aa_alloc_secid()` and `aa_free_secid()` allocate and release secid slots.
- `apparmor_display_secid_mode` controls whether rendered contexts include profile mode.

## Control Flow
Secid allocation locks the xarray, allocates a free integer in the permitted range, stores the label pointer, and writes the assigned value into `label->secid`. Freeing erases the xarray slot under the same lock.

Context conversion resolves a label from a secid or LSM property, then renders it from `root_ns` with absolute-root, subnamespace, and hidden-unconfined flags. Parsing a context string uses the root namespace unconfined label as the base and returns the parsed label's secid.

## Dependencies
- Kernel xarray, GFP allocation, spinlock IRQ protection, and LSM context structures.
- AppArmor label rendering and parsing.
- Root namespace state from `policy_ns.c`.

## Integration Points
- Network secmark code uses label secids for packet mediation.
- Generic LSM APIs call these hooks for secctx conversion.
- Labels receive secids during label allocation/replacement and release them during label destruction.

## Risks
- The xarray intentionally does not pin labels by refcount, so label lifetime and secid erasure must be coordinated elsewhere.
- `apparmor_secctx_to_secid()` parses a label and does not drop a returned label reference in this file, so ownership expectations are tied to label parsing semantics.
- Context rendering uses `GFP_ATOMIC`, which limits allocation behavior in call sites.
- Display mode changes can affect userspace-visible context strings.

## Test/Build Signals
- Build coverage requires AppArmor secid support and generic LSM context interfaces.
- Tests should verify secid allocation ranges, lookup after free, secctx rendering with and without mode, invalid context parse errors, and secmark use of wildcard versus real secids.
- Runtime signals include LSM context strings and secmark audit decisions.

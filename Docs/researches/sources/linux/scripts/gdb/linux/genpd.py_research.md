# Research: sources/linux/scripts/gdb/linux/genpd.py

## Purpose
`genpd.py` registers `lx-genpd-summary`, a GDB command that prints generic power domain status, child domains, and attached devices with runtime PM state.

## Important APIs/data structures
- Cached types include `struct generic_pm_domain`, `struct pm_domain_data`, and `struct device_link`.
- `kobject_get_path()` builds a device path by walking kobject parents.
- `rtpm_status_str()` maps runtime PM fields to strings.
- `LxGenPDSummary` is the command class.

## Control flow
The command checks for `gpd_list`, prints a header, iterates generic power domains, formats status from `status`/`state_idx`, gathers child names from parent links, then lists devices in each domain with runtime PM status.

## Dependencies
It depends on GDB Python, `linux.utils`, and `linux.lists.list_for_each_entry`.

## Integration points
It mirrors `/sys/kernel/debug/pm_genpd/pm_genpd_summary` for debugger use.

## Risks
Runtime status enum ordering is hard-coded. Missing genpd symbols or list corruption cause errors/incomplete output. Recursive kobject path building assumes valid parent chains.

## Test/build signals
Signals include command registration, summary output matching known genpd state, and clear error when no power domains are registered.

# Research: sources/linux/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs.c

## Purpose
`vcap_api_debugfs.c` implements debugfs inspection for VCAP instances and ports. It formats VCAP model/admin metadata, decoded rules, key/action field values, counters, keyset matches, and raw hardware address scans into seq_file-style output.

## Important APIs/Data Structures
- `struct vcap_admin_debugfs_info` ties a `vcap_control` to one `vcap_admin` for instance files.
- `struct vcap_port_debugfs_info` ties a `vcap_control` to one `net_device` for port files.
- Exported functions are `vcap_port_debugfs` and `vcap_debugfs`.
- Formatting helpers include `vcap_debugfs_show_rule_keyfield`, `vcap_debugfs_show_rule_actionfield`, `vcap_debugfs_show_keysets`, `vcap_show_admin_rule`, `vcap_show_admin_info`, `vcap_show_admin`, and `vcap_show_admin_raw`.
- File operations are generated with `DEFINE_SHOW_ATTRIBUTE` for port, decoded instance, and raw instance views.

## Control Flow
`vcap_debugfs` creates a `vcaps` directory under the supplied parent and then creates two read-only files per admin: `raw_<name>_<inst>` and `<name>_<inst>`. Each file stores devm-allocated context pointing to the shared control and admin.

Reading the decoded instance file enters `vcap_debugfs_show`, locks the admin, and calls `vcap_show_admin`. That prints admin/model metadata, then iterates the rule list. Each rule is decoded with `vcap_decode_rule`, printed through `vcap_show_admin_rule`, and freed. Rule output includes id, address range, size, counter id/value/sticky state, chain id, user, priority, state, matching keysets, keyset sizing, individual key fields, actionset sizing, and individual actions.

Reading the raw instance file enters `vcap_raw_debugfs_show`, locks the admin, and scans hardware addresses from `last_valid_addr` down to `first_valid_addr`. It calls `vcap_addr_keysets` at each address and prints aligned rule positions with the detected keyset names.

`vcap_port_debugfs` creates one read-only file named after the netdevice. Reads iterate the control's admins and call the platform `port_info` callback for instance zero entries.

## Dependencies
- Includes `vcap_api_private.h` for internal rule structures and decode/keyset helpers.
- Includes `vcap_api_debugfs.h` for exported declarations and debugfs gating.
- Depends on `vcap_api.c` helper functions for field names, action names, keyset/actionset lookup, byte-order conversion, raw keyset detection, and decoded rule copies.
- Depends on Linux debugfs and seq_file support via the header and `DEFINE_SHOW_ATTRIBUTE`.
- Includes `vcap_api_debugfs_kunit.c` when `CONFIG_VCAP_KUNIT_TEST` is enabled.

## Integration Points
- Platform drivers call `vcap_debugfs` for whole VCAP instance introspection and `vcap_port_debugfs` for per-netdevice status.
- Decoded output is built on the same public/private rule representation as regular clients, which keeps debug output aligned with rule add/readback behavior.
- Raw output is useful for validating hardware row layout independently of the stored software rule list.

## Risks
- Decoded debug output reads hardware while holding `admin->lock`; slow hardware callbacks or failing decode paths can block rule operations.
- Raw scanning reads every valid address and may be expensive on large VCAP instances.
- Key/action formatting contains field-specific presentation choices for IPv4, IPv6, MAC, EtherType, and port masks; new fields may appear as generic integers or hex until formatting is extended.
- Some formatting assumes valid generated field indexes and widths from decoded rules.

## Test/Build Signals
- Builds only when `CONFIG_DEBUG_FS` exposes declarations from `vcap_api_debugfs.h`; the file itself also includes KUnit support under `CONFIG_VCAP_KUNIT_TEST`.
- `vcap_api_debugfs_kunit.c` tests raw keyset detection, admin metadata formatting, raw admin output, and decoded rule formatting against expected strings.
- Runtime signals are debugfs file presence under the caller's parent dentry, readable instance files, and errors from decode/keyset discovery paths printed with `pr_err`.

# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_vcap_debugfs.c

## Purpose

This file provides Sparx5-specific VCAP port diagnostics for the common VCAP debugfs interface. It reads Sparx5 key-selection registers, decodes their enum values into readable strings, prints per-port lookup state, and reports/clears selected sticky bits for IS2 and ES2.

## Important APIs/data structures

- `int sparx5_port_info(struct net_device *ndev, struct vcap_admin *admin, struct vcap_output_print *out)` is the exported callback used by `sparx5_vcap_ops.port_info`.
- `struct vcap_output_print` supplies the destination and `prf` printer callback used for debugfs output.
- Static decode helpers convert raw register fields into labels for IS0 Ethernet/MPLS/MLBS key selection.
- `sparx5_vcap_is0_port_keys`, `sparx5_vcap_is2_port_keys`, `sparx5_vcap_es0_port_keys`, and `sparx5_vcap_es2_port_keys` print lookup enable state and selected keysets per port.
- `sparx5_vcap_is2_port_stickies` and `sparx5_vcap_es2_port_stickies` print sticky indicators and then write the read value back to clear them.

## Control flow

`sparx5_port_info()` obtains `sparx5_port` via `netdev_priv()`, loads `sparx5->vcap_ctrl`, prints the VCAP name for `admin->vtype`, and dispatches by VCAP type. IS0 prints each lookup's `ANA_CL_ADV_CL_CFG` state and key selectors. IS2 prints `ANA_ACL_VCAP_S2_CFG` enable bits, per-lookup `ANA_ACL_VCAP_S2_KEY_SEL` decoding, then sticky bits from `ANA_ACL_SEC_LOOKUP_STICKY`. ES0 prints global ES0 enable and per-port `REW_RTAG_ETAG_CTRL` key mode. ES2 prints per-lookup `EACL_VCAP_ES2_KEY_SEL` decoding and sticky bits from `EACL_SEC_LOOKUP_STICKY`.

## Dependencies

- Includes `sparx5_vcap_debugfs.h`, `sparx5_main_regs.h`, `sparx5_main.h`, `sparx5_vcap_impl.h`, and `sparx5_vcap_ag_api.h`.
- Uses generated register access macros such as `ANA_CL_ADV_CL_CFG_*_GET`, `ANA_ACL_VCAP_S2_KEY_SEL_*_GET`, `REW_ES0_CTRL_ES0_LU_ENA_GET`, and `EACL_VCAP_ES2_KEY_SEL_*_GET`.
- Uses port key-selection enums from `sparx5_vcap_impl.h`.
- Uses VCAP type names from the active `struct vcap_control`.

## Integration points

- Registered through `sparx5_vcap_impl.c` as `.port_info = sparx5_port_info` in `sparx5_vcap_ops`.
- Called from common VCAP debugfs files created by `vcap_debugfs()` and `vcap_port_debugfs()` during Sparx5 VCAP initialization.
- Shares enum mappings with `sparx5_vcap_impl.c`; the debug text should match the configuration written by initialization and `sparx5_vcap_set_port_keyset()`.
- Uses the common output abstraction so it can render into debugfs seq/file output without owning the file operations.

## Risks

- Reading sticky registers has side effects because the functions clear stickies after printing them. Debugging can therefore consume evidence needed by later diagnostic reads.
- Decode switch statements do not have defaults for every selector in the IS2/ES2 inner switches, so unknown future hardware values may produce blank fields instead of explicit unknown labels.
- The output reflects current register state, not the common VCAP API's desired state; transient or failed register writes can show as mismatches.
- The callback assumes `sparx5->vcap_ctrl` and `admin->vtype` are valid when debugfs invokes it.

## Test/build signals

- Build coverage requires `CONFIG_DEBUG_FS` paths and the Sparx5 driver to compile against current register macro names.
- Runtime signal is readable per-port VCAP debugfs output for IS0, IS2, ES0, and ES2 with expected lookup enable/keyset lines.
- Sticky clearing behavior can be validated by generating traffic that selects a key type, reading debugfs once to see a sticky, and reading again to confirm it cleared.
- If port key selection changes through TC/VCAP configuration, debugfs should reflect updated key selector fields.

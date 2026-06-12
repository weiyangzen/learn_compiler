# Research: sources/linux/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.h

## Purpose

`intel_ddi_buf_trans.h` defines the typed representation of DDI buffer translation entries and exposes the initialization hook that assigns a buffer-translation selector to an encoder. It is the contract between static translation tables and the DDI/PHY signal programming code.

## Important APIs and Data Structures

- `struct hsw_ddi_buf_trans` stores Haswell-style `trans1`, `trans2`, and optional Skylake `i_boost` values.
- `struct bxt_ddi_buf_trans` stores Broxton/Geminilake margin, scale, scale enable, and de-emphasis fields.
- `struct icl_ddi_buf_trans` stores combo PHY swing, scalar, cursor, and post-cursor fields.
- `struct icl_mg_phy_ddi_buf_trans` stores MG PHY CRI TX de-emphasis override fields.
- `struct tgl_dkl_phy_ddi_buf_trans` stores DKL PHY vswing, preshoot, and de-emphasis fields.
- `struct dg2_snps_phy_buf_trans` stores SNPS PHY vswing, pre-cursor, and post-cursor values.
- `struct xe3plpd_lt_phy_buf_trans` stores LT PHY tx swing, swing level, pre-cursor, main cursor, and post-cursor values.
- `union intel_ddi_buf_trans_entry` lets a table store one of the platform-specific entry formats.
- `struct intel_ddi_buf_trans` contains the table pointer, entry count, and HDMI default entry index.
- Public API: `is_hobl_buf_trans()` identifies the special HOBL eDP table, and `intel_ddi_buf_trans_init()` installs the `encoder->get_buf_trans` callback.

## Control Flow

This header has no executable control flow. Its structures are populated by static tables in `intel_ddi_buf_trans.c`. `intel_ddi_buf_trans_init()` chooses which selector function an encoder should use, and signal-programming code later reads the selected table through the union member appropriate to the active PHY family.

## Dependencies

The header directly includes `<linux/types.h>` for fixed-width integer and boolean types. It forward-declares `struct intel_encoder` and `struct intel_crtc_state`, keeping the table contract independent of full display type definitions.

## Integration Points

- `intel_ddi_buf_trans.c` defines the table data and selector implementations for these structures.
- `intel_ddi.c` calls `encoder->get_buf_trans`, interprets entries through the correct union member, and clamps levels using `num_entries`.
- PHY-specific signal programming modules must use the matching union member for the selector installed by `intel_ddi_buf_trans_init()`.
- The `hdmi_default_entry` value is consumed by HDMI level selection when VBT does not override the level.

## Risks

- The union is not self-describing; correctness relies on selector and signal-programming code agreeing on the active PHY family.
- `num_entries` is an 8-bit field, adequate for current tables but still a hard limit.
- `hdmi_default_entry` is also an 8-bit field and must remain within the selected table's entry count.
- Adding a new PHY format requires updating this header, the table definitions, table selection, and signal-level consumers together.

## Test and Build Signals

- Build coverage should catch missing struct fields or union-member mismatches when `intel_ddi_buf_trans.c` and signal-level code are compiled.
- Runtime signals are indirect: wrong fields or table selection appear as link-training, HDMI bring-up, signal-integrity, or unsupported-level failures.
- A useful review check is verifying every selector installed in `intel_ddi_buf_trans_init()` returns tables whose union member matches the corresponding `encoder->set_signal_levels` implementation.

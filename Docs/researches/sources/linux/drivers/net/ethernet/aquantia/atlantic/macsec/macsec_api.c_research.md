# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_api.c

## Purpose
This file implements the Aquantia MACsec Security System API. It serializes MDIO access, packs and unpacks public MACsec record structures into 16-bit hardware LUT rows, reads MIB counters, clears counters, and reads/writes egress SA expired status registers.

## Important APIs/Data Structures
Public APIs are the `aq_mss_get_*` and `aq_mss_set_*` functions declared in `macsec_api.h`. Internal raw helpers are `set_raw_ingress_record`, `get_raw_ingress_record`, `set_raw_egress_record`, and `get_raw_egress_record`. `AQ_API_CALL_SAFE` wraps public calls with the MDIO semaphore. The file uses all record and counter structs from `macsec_struct.h` and register overlays from `MSS_Ingress_registers.h` and `MSS_Egress_registers.h`.

## Control Flow
Each public setter validates the table index, packs fields into a local `u16 packed_record[]`, writes the data window in adjacent word pairs, selects table and row, then triggers LUT write. Each getter optionally performs an even-row workaround before reading odd rows, triggers LUT read, reads paired data words, then unpacks fields. Counter getters read fixed MIB rows and combine pairs of 16-bit words into 64-bit counter halves. Clear functions read control words and toggle the ingress or egress clear bit 0-1-0.

## Dependencies
The implementation depends on `aq_mdio_read_word`, `aq_mdio_write_word`, `hw_atl_sem_mdio_get`, `hw_atl_reg_glb_cpu_sem_set`, vendor MMD `MDIO_MMD_VEND1`, Linux `readx_poll_timeout_atomic`, and MACsec table shape constants in `macsec_api.h`.

## Integration Points
Higher-level Atlantic MACsec support calls this API to install classifier, SC, SA, and key records and to collect counters. Firmware-level MACsec messaging is separate in `hw_atl_utils_fw2x.c`; this file programs the MSS tables directly over MDIO.

## Risks
Packing and unpacking are dense and easy to break with off-by-one bit shifts. MDIO reads treat `0xffff` as timeout, which can conflict with legitimate register data if a register can return all ones. Odd-row read workarounds are documented as unsuitable for some devices. Key setters correctly clear local packed key buffers, but getters return key material to callers. Public getters zero output before access; callers still need to handle errors.

## Test/Build Signals
Build checks structure fields and table constants. Runtime validation should include set/get round trips for every record type, index-bound failures with `-EINVAL`, counter reads, counter clear behavior, SA expired status access, and concurrent MDIO users respecting the semaphore.

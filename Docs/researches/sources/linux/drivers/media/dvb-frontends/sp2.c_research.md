# Research: sources/linux/drivers/media/dvb-frontends/sp2.c

## Purpose
`sp2.c` implements the I2C driver for CIMaX SP2/SP2HF conditional access hardware. It bridges Linux DVB CA EN50221 operations to SP2 register writes and to a board-specific CAM memory/control callback supplied through platform data.

## Important APIs and Data Structures
- `sp2_read_i2c()` and `sp2_write_i2c()` perform register-addressed I2C transfers against the `i2c_client`.
- `sp2_ci_op_cam()` is the central CAM access helper. It selects attribute or I/O access mode in module-control register `0x00`, then calls the board-specific `ci_control` callback.
- Exported CA callbacks include `sp2_ci_read_attribute_mem()`, `sp2_ci_write_attribute_mem()`, `sp2_ci_read_cam_control()`, `sp2_ci_write_cam_control()`, `sp2_ci_slot_reset()`, `sp2_ci_slot_shutdown()`, `sp2_ci_slot_ts_enable()`, and `sp2_ci_poll_slot_status()`.
- `sp2_init()` fills `struct dvb_ca_en50221` callbacks, initializes the SP2 register block, locks registers, powers the slot, and registers the CA device with `dvb_ca_en50221_init()`.
- `sp2_probe()` and `sp2_remove()` are the I2C driver lifecycle hooks.

## Control Flow
Probe receives `struct sp2_config` through `client->dev.platform_data`, allocates `struct sp2`, stores the client, DVB adapter, private pointer, and CI callback, then calls `sp2_init()`. Initialization writes a 34-byte CIMaX setup block starting at register `0x00`, locks registers through `0x1f`, powers the slot through `0x18`, and registers one EN50221 slot.

CAM memory/control operations enter through DVB CA callbacks. `sp2_ci_op_cam()` rejects nonzero slots, updates the SP2 access selector bits only when the requested space differs from cached `module_access_type`, invokes `ci_control(s->priv, read, addr, data, &mem)`, and returns read data or success.

Slot reset asserts `SP2_MOD_CTL_RST`, waits briefly, deasserts reset, then waits one second for CAM readiness. TS enable sets both `SP2_MOD_CTL_TSOEN` and `SP2_MOD_CTL_TSIEN`. Slot status polling is throttled to one I2C read per second and maps `SP2_MOD_CTL_DET` to present/ready flags.

## Dependencies
The file depends on `sp2_priv.h`, which provides the state object and module-control bit definitions. It uses Linux I2C client/adapter APIs, device logging, memory allocation, sleep/jiffies helpers, and the DVB CA EN50221 core.

## Integration Points
SP2 is integrated as an `i2c_driver` named `"sp2"`. Board glue provides platform data with a `dvb_adapter`, a private cookie, and a `ci_control` callback that performs the actual CAM bus read/write transaction. The DVB CA core invokes the function pointers installed in `s->ca`.

## Risks
- `sp2_probe()` does not explicitly validate `client->dev.platform_data` before dereferencing `cfg`; incorrect board registration can crash.
- `ci_control` is stored as `void *` in public/private structs and cast to a fixed function pointer type inside `sp2_ci_op_cam()`, so type mismatches are compile-time invisible.
- `sp2_ci_slot_ts_enable()` ignores the return value of its initial `sp2_read_i2c()` and may write using an uninitialized `buf` if the read fails.
- The driver supports only slot `0`; callers passing other slots receive `-EINVAL`.
- Status polling returns `0` on I2C read failure, which is indistinguishable from no CAM present.

## Test and Build Signals
Build with the SP2 I2C driver enabled should resolve DVB CA and I2C symbols and instantiate `module_i2c_driver(sp2_driver)`. Runtime signals include a successful `"CIMaX SP2 successfully attached"` log, successful 34-byte register initialization, EN50221 registration for one slot, CAM present/ready transitions on register bit `SP2_MOD_CTL_DET`, working attribute/control memory callbacks, reset timing, and TS enable register updates.

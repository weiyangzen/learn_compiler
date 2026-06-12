# Research: sources/linux/drivers/media/dvb-frontends/dvb-pll.h

## Purpose
`dvb-pll.h` is the public interface for the simple DVB PLL helper. It defines stable descriptor IDs used by board drivers and exposes `dvb_pll_attach()` when the helper is reachable.

## Important APIs/Data Structures
The header defines `DVB_PLL_*` numeric IDs for supported Thomson, LG, Infineon, Panasonic, Philips, ALPS, Samsung, Opera, Friio, and EarthSoft PT1 tuner variants. `struct dvb_pll_config` carries the frontend pointer used by the I2C-driver probe path. The exported API is `dvb_pll_attach(struct dvb_frontend *fe, int pll_addr, struct i2c_adapter *i2c, unsigned int pll_desc_id)`.

## Control Flow
There is no runtime logic beyond Kconfig selection. When `CONFIG_DVB_PLL` is reachable, callers get the external attach declaration. Otherwise, the inline stub logs that the driver is disabled and returns `NULL`.

## Dependencies
The header depends on `<linux/i2c.h>` and `<media/dvb_frontend.h>`. Callers must also use the descriptor IDs consistently with the descriptor table in `dvb-pll.c`.

## Integration Points
Demodulator or board drivers include this header to attach a simple tuner to an existing frontend. I2C-based instantiation passes `struct dvb_pll_config` through platform data and still relies on the frontend pointer declared here.

## Risks
The descriptor IDs are an ABI-like contract inside the kernel tree; reordering or reusing numbers would attach the wrong tuner. The disabled stub uses `printk(KERN_WARNING)` rather than `pr_warn`, matching older style but creating a direct logging dependency.

## Test/Build Signals
Compilation with `CONFIG_DVB_PLL=m/y` should resolve `dvb_pll_attach`; disabled builds should still compile callers through the inline stub. Header tests are mostly integration builds of board drivers that reference the ID constants.

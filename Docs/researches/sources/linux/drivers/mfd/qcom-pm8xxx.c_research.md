# Research: sources/linux/drivers/mfd/qcom-pm8xxx.c

## Purpose

This file is the core driver and interrupt controller for older Qualcomm SSBI PM8xxx PMICs, including PM8058/PM8921-style IRQ blocks and PM8821's different two-master layout. It creates an SSBI-backed regmap, exposes a linear IRQ domain, requests the parent IRQ, and populates child devices from device tree.

## Important APIs/Data Structures

- `struct pm_irq_chip` stores the regmap, IRQ-domain pointer, master/block counts, selected IRQ operations, and per-hwirq config bytes.
- `struct pm_irq_data` selects IRQ count, `irq_chip`, and top-level handler for PM8xxx versus PM8821.
- `pm8xxx_irq_chip` implements mask/ack, unmask, set_type, and line-level state reads for standard PM8xxx IRQ registers.
- `pm8821_irq_chip` implements PM8821-specific mask/ack, unmask, and line-level state reads.
- `pm8xxx_irq_domain_ops` maps two-cell firmware IRQ specs into the linear IRQ domain.

## Control Flow

- `pm8xxx_probe()` selects match data, gets the platform IRQ, initializes an SSBI regmap using `ssbi_reg_read` and `ssbi_reg_write`, and logs two hardware revision registers.
- It allocates `struct pm_irq_chip` with a flexible `config[]` sized for the variant's IRQ count, initializes block/master counts, and creates a linear IRQ domain.
- Probe requests the parent IRQ with the variant top-level handler, marks it wake-capable, and populates child devices with `of_platform_populate()`.
- Standard PM8xxx interrupt handling reads the root register, walks set master bits, reads block status, and dispatches each set bit via `generic_handle_domain_irq()`.
- PM8821 handling reads master 0, optionally master 1, maps blocks through its per-master register layout, and dispatches domain IRQs.
- Removal depopulates children and removes the IRQ domain.

## Dependencies

- Depends on platform devices, SSBI bus helpers, regmap, irqdomain, chained/nested IRQ infrastructure, OF platform population, and MFD core.
- Matches `qcom,pm8058`, `qcom,pm8821`, and `qcom,pm8921`.
- Children are discovered from DT nodes under the PMIC core.

## Integration Points

- Child drivers consume IRQs from the linear IRQ domain using two-cell firmware specs.
- The parent SSBI device is the actual bus transport context for the regmap.
- IRQ wake is enabled on the parent interrupt, allowing PMIC events to wake the system.
- `of_platform_populate()` binds function-specific children only after the PMIC IRQ domain is ready.

## Risks

- Standard PM8xxx IRQ configuration requires selecting a block before reading or writing IRQ registers; spinlock coverage is essential.
- `pm8xxx_irq_set_type()` stores state in `config[]`; bad hwirq mapping can corrupt unrelated IRQ configuration.
- PM8821 has a distinct block numbering formula; off-by-one errors would misroute interrupts.
- If `devm_request_irq()` fails after creating the domain, the current probe path returns without explicit `irq_domain_remove()`.
- Child interrupts depend on DT hwirq numbers staying within the variant's `num_irqs`.

## Test/Build Signals

- Build signal: SSBI regmap callbacks and irqdomain APIs must be available.
- Probe signal: logs should show PMIC revision 1 and 2 reads before child population.
- IRQ signal: parent IRQ activity should fan out to child virqs via `generic_handle_domain_irq()`.
- DT signal: unsupported compatible or missing platform IRQ should fail probe early.

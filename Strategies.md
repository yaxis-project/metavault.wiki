All strategies _must_:

- Inherit BaseStrategy and implement its functions
- Call `_payHarvestFees(address _token)` in `_harvest()`
- Have 0 external state-changing functions
- Pass with the same standard test suite

## Strategy Development

### Research

When researching a project for its potential to be a strategy, here are some things to consider:

- Is there impermanent loss?
  - Impermanent loss is bad for most strategies because users will need to be able to deposit and withdraw as-needed, making impermanent loss permanent for each interaction.
- Does the project support multiple deposit tokens?
  - If so, consider making a general strategy that can be deployed for any of their supported tokens, avoid hard-coding token addresses in the strategy.
- Will the strategy use a token different than the want token of the vault?
  - If so, you'll need to use a converter to convert back to the vault's want token on withdraw.

### Development

Once you've determined that the project is a good candidate for a strategy, follow these general steps:

- Capture the necessary interface to interact with the project
  - Store interface in `contracts/interfaces/`
- Write mock contracts to emulate the project's behavior
  - Store mocks in `contracts/metavault/mock/`
- Create a strategy which inherits from BaseStrategy
  - Store strategies in `contracts/metavault/strategies/`
- Create a deployment script for the strategy
  - Store deployments in `deploy/`
- Copy an existing strategy's test file and update the before section
  - Store test files in `test/metavault/`

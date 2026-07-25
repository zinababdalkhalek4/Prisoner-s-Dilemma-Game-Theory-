# Prisoner-s-Dilemma-Game-Theory-
his study explores and assesses the performance of reinforcement learning algorithms in the context of playing against a random opponent in an Iterated Prisoner's Dilemma (IPD) game environment.

1. Approaches Used
Environment: Custom game environment employing a payoff matrix for the Prisoner's Dilemma, competing with a random agent (50% Cooperate / 50% Defect).
Q-Learning (value-based / tabular): Classical Q-learning using tabular representation of state-action value updates towards optimal action.
DQN (Deep Q-Network): Neural network function approximation using Replay Buffer and Target Network.
Policy Gradient (REINFORCE): A policy gradient method maximizing the action probability using gradient ascent approach.

2.  Major Results
Convergence to Nash Equilibrium: Each of the algorithms converged independently to Defect (D) as the optimal decision to make, representing the most secure and mathematically sound solution when facing a random opponent.
Policy Convergence: In the framework of Policy Gradient algorithm, the probability of making Defect (D) was found to be 96.6%, while Cooperate (C) probability was 3.4%.

Loss Convergence: DQN approach showed stable decrease in Mean Squared Error (MSE) loss during the training process.
